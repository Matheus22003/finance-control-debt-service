# Finance Control - Debt Service

**English** | [Português (Brasil)](README.pt-BR.md)

[![CI](https://github.com/Matheus22003/finance-control-debt-service/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Matheus22003/finance-control-debt-service/actions/workflows/ci.yml)

Microservice responsible for people, friendships, groups, shared expenses, splits, payments, history, historical reports and simplified settlements. Within Finance Control, it is consumed only by the BFF.

## Place in the architecture

This service is internal: it neither issues nor validates JWT and must not be
accessed by clients. The [`finance-control-bff`](https://github.com/Matheus22003/finance-control-bff)
is the only public component and owns authentication. Debt Service keeps its own
database and never accesses the Finance Service database.

```mermaid
flowchart LR
    Clients[Web and mobile] -->|HTTPS /api/v1| BFF[BFF: authentication and authorization]
    BFF -->|Internal HTTP| Finance[Finance Service]
    BFF -->|Internal HTTP + user identity| Debt[Debt Service]
    BFF --> BffDb[(BFF PostgreSQL)]
    Finance --> FinanceDb[(Finance PostgreSQL)]
    Debt --> DebtDb[(Debt PostgreSQL)]
```

Each service accesses only its own database. `X-Finance-Control-User-Id` is an
internal user scope header, not a credential; the network must prevent direct
client access to this service.

### Project map

| Repository | Role |
|---|---|
| [`finance-control-frontend`](https://github.com/Matheus22003/finance-control-frontend) | Angular web client |
| [`finance-control-mobile`](https://github.com/Matheus22003/finance-control-mobile) | Native Expo client |
| [`finance-control-bff`](https://github.com/Matheus22003/finance-control-bff) | Public API and aggregation |
| [`finance-control-finance-service`](https://github.com/Matheus22003/finance-control-finance-service) | Income, expenses and planning |
| `finance-control-debt-service` | People, friendships, groups, debts, payments and settlement |
| [`finance-control-infra`](https://github.com/Matheus22003/finance-control-infra) | PostgreSQL, networks, Compose and deployment |
| [`finance-control-docs`](https://github.com/Matheus22003/finance-control-docs) | Contracts, architecture and operations |

Use the Compose project in `finance-control-infra` to validate integration with the BFF and PostgreSQL. Internal lifecycle endpoints must never be published.

### Current operating state (2026-12-18)

In the current zero-cost production topology, Debt Service runs on ZimaOS with its own isolated local PostgreSQL `17` database (`17.12`: `fc_debt`, without exposing host port `5432`). Neon is preserved intact only as a reserve and is not the active primary database. The service is consumed exclusively via the BFF by the Angular web client on Vercel and the internal Android APK `1.0.1` (`versionCode 6`, validated on Android on 2026-12-18).

## Stack

- .NET `10` (SDK `10.0.301` in [global.json](global.json), ASP.NET Core runtime `10.0.10` in [Dockerfile](Dockerfile))
- Minimal APIs
- Entity Framework Core `10.0.10`
- Npgsql EF Core Provider `10.0.3`
- PostgreSQL
- Native OpenAPI 3.1
- Scalar and Swagger UI
- ProblemDetails
- Docker

## Domain model

`Debt` is a shared expense and the aggregate root. Each debt has:

- one paying person;
- one or more shares (`DebtShare`);
- payments applied to shares;
- append-only change history;
- `OPEN` or `PAID` status.

The paying person may or may not participate in the split. When they participate, their own share starts settled. Share totals must equal the total amount exactly.

One person can be marked as `isCurrentUser`. The summary uses that person to calculate what they owe and what they are owed.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Application status |
| `GET` | `/api/v1/people` | Lists people |
| `GET` | `/api/v1/people/{id}` | Gets one person |
| `POST` | `/api/v1/people` | Creates a person |
| `PUT` | `/api/v1/people/{id}` | Updates a person |
| `DELETE` | `/api/v1/people/{id}` | Deletes a person without links |
| `GET` | `/api/v1/friends` | Lists confirmed friendships |
| `GET` | `/api/v1/friends/requests/incoming` | Lists incoming friend requests |
| `GET` | `/api/v1/friends/requests/outgoing` | Lists outgoing friend requests |
| `POST` | `/api/v1/friends/requests` | Sends a friend request |
| `POST` | `/api/v1/friends/requests/{friendshipId}/accept` | Accepts a friend request |
| `POST` | `/api/v1/friends/requests/{friendshipId}/reject` | Rejects a friend request |
| `DELETE` | `/api/v1/friends/{friendUserId}` | Removes a friendship |
| `GET` | `/api/v1/groups` | Lists groups for the current user |
| `GET` | `/api/v1/groups/{groupId}` | Gets one group |
| `POST` | `/api/v1/groups` | Creates a group |
| `PUT` | `/api/v1/groups/{groupId}` | Updates a group |
| `DELETE` | `/api/v1/groups/{groupId}` | Deletes a group |
| `POST` | `/api/v1/groups/{groupId}/members` | Adds a member to a group |
| `DELETE` | `/api/v1/groups/{groupId}/members/{memberUserId}` | Removes a member from a group |
| `GET` | `/api/v1/debts` | Lists shared expenses |
| `GET` | `/api/v1/debts/{id}` | Gets one shared expense |
| `POST` | `/api/v1/debts` | Creates an expense and its shares |
| `PUT` | `/api/v1/debts/{id}` | Updates description, category and due date |
| `DELETE` | `/api/v1/debts/{id}` | Deletes the aggregate |
| `GET` | `/api/v1/debts/summary` | Summary for the current person |
| `GET` | `/api/v1/debts/reports/overview?from=yyyy-MM-dd&to=yyyy-MM-dd` | Returns historical debt report for a date range |
| `GET` | `/api/v1/debts/settlements/simplified` | Suggests net transfers |
| `GET` | `/api/v1/debts/settlements/simplified/transfers` | Lists the active simplified plan |
| `GET` | `/api/v1/debts/settlements/simplified/transfers/pending-confirmation` | Lists transfers awaiting confirmation |
| `POST` | `/api/v1/debts/settlements/simplified/transfers` | Registers a suggested transfer |
| `POST` | `/api/v1/debts/settlements/simplified/transfers/{transferId}/confirm` | Confirms receipt |
| `POST` | `/api/v1/debts/settlements/simplified/transfers/{transferId}/reject` | Rejects the transfer and cancels the plan |
| `GET` | `/api/v1/debts/payments/pending-confirmation` | Lists share payments awaiting creditor confirmation |
| `GET` | `/api/v1/debts/{debtId}/payments` | Lists debt payments |
| `POST` | `/api/v1/debts/{debtId}/shares/{shareId}/payments` | Records a share payment |
| `PUT` | `/api/v1/debts/{debtId}/payments/{paymentId}` | Corrects a payment |
| `DELETE` | `/api/v1/debts/{debtId}/payments/{paymentId}` | Removes a payment and reopens the debt when needed |
| `POST` | `/api/v1/debts/{debtId}/payments/{paymentId}/confirm` | Confirms receipt of a share payment |
| `POST` | `/api/v1/debts/{debtId}/payments/{paymentId}/reject` | Rejects a pending share payment |
| `GET` | `/api/v1/debts/{debtId}/history` | Gets debt history |
| `GET` | `/api/v1/debts/analysis-context` | Calculates totals, due dates and concentrations for BFF analysis |

Internal lifecycle and synchronization endpoints:

- `GET /api/v1/internal/account-data/deletion-eligibility`: checks pending items that block account deletion;
- `DELETE /api/v1/internal/account-data`: removes private links and anonymizes completed history;
- `PUT /api/v1/internal/user-snapshots/{userId}`: synchronizes user display name and email snapshot from the BFF.

Internal endpoints receive the user context from the BFF (`X-Finance-Control-User-Id` on account-data routes) and are restricted to the internal Docker Compose network. Account deletion is idempotent.

See [FinanceControl.DebtService.http](FinanceControl.DebtService/src/FinanceControl.DebtService/FinanceControl.DebtService.http), the [versioned OpenAPI contract](openapi/openapi-v1.json) and [Endpoints](FinanceControl.DebtService/src/FinanceControl.DebtService/Endpoints) for payload and response details.

In `Development` and `Testing`, these interfaces are also mapped:

- OpenAPI: `/openapi/v1.json`
- Scalar: `/scalar/v1`
- Swagger UI: `/swagger`

## Debt analysis context

The `/api/v1/debts/analysis-context` endpoint deterministically calculates the user's position across accessible debts, including payable and receivable totals, settled and overdue items, upcoming due dates, and concentration by category and group. Debt Service owns every calculation. The BFF sanitizes the result before sending it to any AI provider.

## Simplified settlements

The service calculates each person's net balance across pending shares. A deterministic algorithm matches debtors and creditors and produces at most `n - 1` transfers for `n` people with a non-zero balance.

The calculation remains a projection without side effects. When the payer registers a suggestion, the service creates a plan with a snapshot of the original shares and every required simplified transfer. Each recipient confirms receipt. Only after all confirmations does the plan distribute payments across the original shares and settle debts atomically.

If any debt changes while the plan is active, the plan is cancelled and must be recalculated. A rejection also cancels the whole plan, preventing partial settlement or inconsistent balances.

## Persistence

The schema is managed by 5 Entity Framework Core migrations in [Persistence/Migrations](FinanceControl.DebtService/src/FinanceControl.DebtService/Persistence/Migrations). The application runs `Database.MigrateAsync()` at startup outside test environments. In production, the service uses its dedicated local PostgreSQL `17` database on ZimaOS (Neon preserved only as a reserve, zero cost).

Required outside `Development`:

```text
ConnectionStrings__DebtDatabase
```

Local default in `appsettings.Development.json`:

```text
Host=localhost;Port=5432;Database=finance_control_debt;Username=debt_app;Password=[redacted]
```

## Authentication and access

Debt Service does not issue or validate JWTs. The BFF remains the only authentication boundary and the service stays on the internal Docker Compose network.

## Observability

Each request receives a UUID in the `X-Correlation-ID` header. The service preserves a valid value propagated by the BFF or generates a new one, returns it in the response and includes it in ProblemDetails. JSON logs include the correlation ID, method, path, HTTP status and duration without financial payloads or sensitive data.

## Local execution

The SDK is pinned to `10.0.301` by [global.json](global.json) (`latestPatch`) and `dotnet-ef` is pinned to `10.0.10` by the [local tool manifest](FinanceControl.DebtService/.config/dotnet-tools.json).

```powershell
Set-Location FinanceControl.DebtService
dotnet tool restore
dotnet restore FinanceControl.DebtService.sln --locked-mode
dotnet run --project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj
```

The local profile uses `http://localhost:5085`; the container listens on port `8082` (configured in [Dockerfile](Dockerfile)).

## Migrations

```powershell
dotnet ef migrations add MigrationName `
  --project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj `
  --startup-project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj `
  --output-dir Persistence/Migrations
```

## Tests

The [test factory](FinanceControl.DebtService/tests/FinanceControl.DebtService.Tests/DebtServiceApplicationFactory.cs)
replaces PostgreSQL with EF Core InMemory `10.0.10` and skips relational initialization.
Automated InMemory tests do not validate PostgreSQL `17` migrations (used in production
on ZimaOS, with Neon preserved only as a reserve), relational constraints,
lock/concurrency semantics, backup/restore or integrated delivery through the BFF.
`/health` registers no database or dependency checks in `Program.cs`.

```powershell
Set-Location FinanceControl.DebtService
dotnet restore FinanceControl.DebtService.sln --locked-mode
dotnet test FinanceControl.DebtService.sln --configuration Release --no-restore
```

## Continuous integration

The [ci.yml](.github/workflows/ci.yml) workflow runs on pushes and pull requests to
`main` and `develop`, and supports manual runs. It validates the OpenAPI snapshot with
oasdiff (blocking breaking changes classified as errors on PRs whose base has a contract),
restores locked dependencies, runs Release tests and validates the Debt Service Docker image.

The [publish-image.yml](.github/workflows/publish-image.yml) workflow publishes
`ghcr.io/matheus22003/finance-control-debt-service` for `linux/amd64` and `linux/arm64`,
with SBOM and provenance, on pushes to `main`/`develop`, `v*` tags or manual runs.
`main` and `develop` receive the branch tag and `sha-<first 12 characters>`; `v*` tags
lose the `v` prefix; manual runs on another branch use `manual-<12 characters>`.
CI and publication are separate workflows; publication does not wait for the CI workflow
result. There is no path filter: merging only README changes into `main` can also publish
an image. A consumer with automatic updates may deploy it; publication, deployment and
database migration are distinct operations.

## Direct package versions

Application:

- `Microsoft.AspNetCore.OpenApi` `10.0.10`
- `Microsoft.EntityFrameworkCore` `10.0.10`
- `Microsoft.EntityFrameworkCore.Relational` `10.0.10`
- `Microsoft.EntityFrameworkCore.Design` `10.0.10`
- `Npgsql.EntityFrameworkCore.PostgreSQL` `10.0.3`
- `Microsoft.OpenApi` `2.11.0`
- `Scalar.AspNetCore` `2.16.17`
- `Swashbuckle.AspNetCore.SwaggerUI` `10.2.3`

Tests:

- `Microsoft.AspNetCore.Mvc.Testing` `10.0.10`
- `Microsoft.EntityFrameworkCore.InMemory` `10.0.10`
- `Microsoft.NET.Test.Sdk` `18.8.1`
- `xunit` `2.9.3`
- `xunit.runner.visualstudio` `3.1.5`

## Version sources and contributing

Exact versions are in [global.json](global.json), the
[application project](FinanceControl.DebtService/src/FinanceControl.DebtService/FinanceControl.DebtService.csproj),
[test project](FinanceControl.DebtService/tests/FinanceControl.DebtService.Tests/FinanceControl.DebtService.Tests.csproj),
their `packages.lock.json` files and the [Dockerfile](Dockerfile).
Use PRs for changes and run the checks above. API changes must keep the OpenAPI
contract and BFF compatible. Keep `README.md` (English) and `README.pt-BR.md`
synchronized, including commands, links and diagrams; both languages should be
reviewed before merging.
