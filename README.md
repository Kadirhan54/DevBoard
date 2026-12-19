# DevBoard

A multi-tenant project management backend (projects, boards, tasks) built with .NET 9. It started as a layered monolith and is being split into microservices that communicate over HTTP and RabbitMQ.

## Architecture

```mermaid
flowchart LR
    Client([API client]) --> GW[API Gateway<br/>YARP + JWT]
    GW --> ID[Identity]
    GW --> PR[Projects]
    GW --> TS[Tasks]
    TS -->|board check over HTTP| PR
    PR -.->|BoardDeleted| MQ{{RabbitMQ}}
    TS -.->|TaskCreated| MQ
    MQ -.-> TS
    MQ -.-> NT[Notifications]
    ID --- IDB[(PostgreSQL)]
    PR --- PDB[(PostgreSQL)]
    TS --- TDB[(PostgreSQL)]
    TS --- S3[(MinIO)]
```

| Component | Responsibility |
|---|---|
| **API Gateway** | Routes requests with YARP and validates JWTs on every route except register and login |
| **Identity** | Users, roles and tenants (ASP.NET Core Identity); issues JWTs carrying a tenant claim |
| **Projects** | Projects and boards; filters data by tenant |
| **Tasks** | Tasks and file attachments stored in MinIO |
| **Notifications** | Consumes task events and prepares email notifications |
| **DevBoard.Api** | The original monolith, kept while features move to the services |

## Highlights

- **Database per service:** Identity, Projects and Tasks each own a PostgreSQL database.
- **Event-driven cleanup:** deleting a board publishes `BoardDeletedEvent`, and the Tasks service removes that board's tasks.
- **Multi-tenancy:** the tenant comes from the JWT and is applied through EF Core global query filters in the monolith and the Projects service.
- **Outbox pattern:** the monolith saves task-created events to an outbox table in the same transaction as the task; a background service publishes them in batches with limited retries.
- **File attachments:** uploads are checked for size and type, and images get a thumbnail.

## Tech stack

.NET 9, ASP.NET Core, Entity Framework Core, PostgreSQL, RabbitMQ, MassTransit, YARP, ASP.NET Core Identity, JWT, MinIO, Docker Compose, Swagger. The client prototype uses React, TypeScript and Vite.

## Getting started

You need Docker with Docker Compose.

```bash
git clone https://github.com/Kadirhan54/DevBoard.git
cd DevBoard
docker compose up --build
```

Databases are migrated and filled with demo data on startup.

| Service | URL |
|---|---|
| API Gateway | http://localhost:5000 |
| Identity | http://localhost:5001 |
| Projects | http://localhost:5002 |
| Tasks | http://localhost:5003 |
| Notifications | http://localhost:5004 |
| RabbitMQ management | http://localhost:15672 |
| MinIO console | http://localhost:9001 |

Log in with a demo user to get a token:

```bash
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@acme.com","password":"Admin123!"}'
```

Send it as `Authorization: Bearer <token>` on other requests.

The credentials and keys in this repository are for local development only.

## API overview

All of these go through the gateway.

| Method | Path |
|---|---|
| POST | `/api/v1/auth/register`, `/api/v1/auth/login` |
| GET | `/api/v1/users`, `/api/v1/users/{id}` |
| GET, POST | `/api/v1/projects`, `/api/v1/boards`, `/api/v1/tasks` |
| GET | `/api/v1/projects/{id}`, `/api/v1/boards/{id}`, `/api/v1/tasks/{id}` |
| DELETE | `/api/v1/projects/{id}`, `/api/v1/boards/{id}` |

Attachment endpoints (`/api/tasks/{taskId}/attachments`) are currently available only on the Tasks service directly.

## Status

Work in progress. Still to do:

- Enforce authorization inside the Projects and Tasks services, not only at the gateway
- Add tenant filtering to the Tasks service
- Authenticate service-to-service calls, which notification emails depend on
- Bring the outbox pattern to the new services
- Connect the React client to the gateway
- Add automated tests

## Contributors

Built and maintained by [Kadirhan Sağlam](https://github.com/Kadirhan54), with contributions from [mhmd-ahsan](https://github.com/mhmd-ahsan).
