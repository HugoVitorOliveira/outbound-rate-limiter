                           ┌──────────────────────────────┐
                           │        CLIENT / PORTAL       │
                           └──────────────┬───────────────┘
                                          │
                    ┌─────────────────────┴─────────────────────┐
                    │                                           │
                    ▼                                           ▼
        POST /dispatch                               Admin APIs (CRUD)
        GET /jobs/{id} (polling)                /partners /accounts /rotate-secret
                    │                                           │
                    └─────────────────────┬─────────────────────┘
                                          ▼
        ┌───────────────────────────────────────────┐
        │         API SERVICE (Quarkus)             │
        │            Control Plane                  │
        └───────────────────────────────────────────┘
        │             │               │
        │             │               │
        │             │               ├──────────────► RBAC/Auth
        │             │
        │             ├──────────────► Audit Logs
        │
        ├────────────────────────────► MongoDB
        │                              - partners
        │                              - partner_accounts
        │                              - dispatch_jobs (create)
        │                              - audit_logs
        │
        ├────────────────────────────► Redis
        │                              - cfg:partner:*
        │                              - cfg:account:*
        │                              (cache warmup)
        │
        └────────────────────────────► RabbitMQ
                                       publish job
                                            │
                                            ▼
        ┌─────────────────────────────────────────────────────────┐
        │                 WORKER SERVICE (Quarkus)                │
        │                  Execution Plane                        │
        └─────────────────────────────────────────────────────────┘
            │
            ▼
        ┌───────────────────────┐
        │   RabbitMQ Consumer   │
        └──────────┬────────────┘
                   │
                   ▼
        ┌───────────────────────┐
        │  Partner Resolver     │
        └───────────┬───────────┘
                    │
                    ├── Redis cache hit?
                    │      cfg:partner:crm
                    │
                    └── Mongo fallback

                               ▼
                    ┌───────────────────────┐
                    │  Account Resolver     │
                    └──────────┬────────────┘
                               │
                               ├── Redis cache hit?
                               │      cfg:account:crm:prod
                               │
                               └── Mongo fallback

                               ▼
                    ┌───────────────────────┐
                    │ Config Merge Engine   │
                    │ (partner + account)   │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │   Redis Rate Limiter  │
                    │   Token Bucket        │
                    └──────────┬────────────┘
                               │
                               │ keys:
                               │ rate:crm:prod
                               │ rate:ford:dealer-sp
                               ▼
                    ┌───────────────────────┐
                    │    Auth Manager       │
                    └──────────┬────────────┘
                               │
                               │ Redis token cache
                               │ auth:crm:prod
                               ▼
                    ┌───────────────────────┐
                    │   Dispatch Engine     │
                    │  HTTP Client/Quarkus  │
                    └──────────┬────────────┘
                               │
                               ▼
                       External Partner API
                               │
                               ▼
                    ┌───────────────────────┐
                    │  Retry / DLQ Engine   │
                    └──────────┬────────────┘
                               │
                               ├── transient error → retry
                               ├── fatal error → fail
                               └── max retries → DLQ

                               ▼
                    ┌───────────────────────┐
                    │ Job Status Updater    │
                    └──────────┬────────────┘
                               │
                               ├──────────► MongoDB
                               │             dispatch_jobs
                               │             delivery_attempts
                               │
                               └──────────► Redis
                                             job cache/status

                               ▼
                    ┌───────────────────────┐
                    │ Response Delivery     │
                    └──────────┬────────────┘
                               │
               ┌───────────────┴────────────────┐
               │                                │
               ▼                                ▼
       Polling endpoint                  Webhook Notifier
GET /jobs/{id}                      POST callbackUrl