# Finance Control - Debt Service

**English** | [Português (Brasil)](README.pt-BR.md)

Microservice responsible for people, shared expenses, splits, payments, history and simplified settlements.

## Place in the architecture

This service is internal. The [finance-control-bff](https://github.com/Matheus22003/finance-control-bff) is the only public component and owns authentication. Debt Service keeps its own database and never accesses the Finance Service database.

### Project map

| Repository | Role |
|---|---|
| [finance-control-bff](https://github.com/Matheus22003/finance-control-bff) | Public API and aggregation |
| [finance-control-finance-service](https://github.com/Matheus22003/finance-control-finance-service) | Finance domain |
| finance-control-debt-service | People, friendships, groups, debts, payments and settlement |
| [finance-control-infra](https://github.com/Matheus22003/finance-control-infra) | PostgreSQL, networks, Compose and deployment |
| [finance-control-docs](https://github.com/Matheus22003/finance-control-docs) | Contracts, architecture and operations |

Use the Compose project in `finance-control-infra` to validate integration with the BFF and PostgreSQL. Internal lifecycle endpoints must never be published.

## Stack

- .NET `10`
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
| `GET` | `/api/v1/debts` | Lists shared expenses |
| `GET` | `/api/v1/debts/{id}` | Gets one shared expense |
| `POST` | `/api/v1/debts` | Creates an expense and its shares |
| `PUT` | `/api/v1/debts/{id}` | Updates description, category and due date |
| `DELETE` | `/api/v1/debts/{id}` | Deletes the aggregate |
| `GET` | `/api/v1/debts/summary` | Summary for the current person |
| `GET` | `/api/v1/debts/settlements/simplified` | Suggests net transfers |
| `GET` | `/api/v1/debts/settlements/simplified/transfers` | Lists the active simplified plan |
| `GET` | `/api/v1/debts/settlements/simplified/transfers/pending-confirmation` | Lists transfers awaiting confirmation |
| `POST` | `/api/v1/debts/settlements/simplified/transfers` | Registers a suggested transfer |
| `POST` | `/api/v1/debts/settlements/simplified/transfers/{transferId}/confirm` | Confirms receipt |
| `POST` | `/api/v1/debts/settlements/simplified/transfers/{transferId}/reject` | Rejects the transfer and cancels the plan |
| `GET` | `/api/v1/debts/{id}/payments` | Lists debt payments |
| `POST` | `/api/v1/debts/{id}/shares/{shareId}/payments` | Records a share payment |
| `PUT` | `/api/v1/debts/{id}/payments/{paymentId}` | Corrects a payment |
| `DELETE` | `/api/v1/debts/{id}/payments/{paymentId}` | Removes a payment and reopens the debt when needed |
| `GET` | `/api/v1/debts/{id}/history` | Gets debt history |
| `GET` | `/api/v1/debts/analysis-context` | Calculates totals, due dates and concentrations for BFF analysis |

Internal lifecycle endpoints:

- `GET /api/v1/internal/account-data/deletion-eligibility`: checks pending items that block account deletion;
- `DELETE /api/v1/internal/account-data`: removes private links and anonymizes completed history.

Internal endpoints receive the user in the `X-Finance-Control-User-Id` header sent by the BFF and are restricted to the internal Docker Compose network. Deletion is idempotent.

In `Development`, these interfaces are also available:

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

The schema is managed by Entity Framework Core migrations. The application runs `Database.MigrateAsync()` at startup outside test environments.

Required outside `Development`:

\`\`\`text
ConnectionStrings__DebtDatabase
\`\`\`

Local default in `appsettings.Development.json`:

\`\`\`text
Host=localhost;Port=5432;Database=finance_control_debt;Username=debt_app;Password=[redacted]
\`\`\`

## Authentication and access

Debt Service does not issue or validate JWTs. The BFF remains the only authentication boundary and the service stays on the internal Docker Compose network.

## Observability

Each request receives a UUID in the `X-Correlation-ID` header. The service preserves a valid value propagated by the BFF or generates a new one, returns it in the response and includes it in ProblemDetails. JSON logs include the correlation ID, method, path, HTTP status and duration without financial payloads or sensitive data.

## Local execution

The SDK is pinned to `10.0.301` by `global.json` and `dotnet-ef` is pinned to `10.0.10` by the local tool manifest.

\`\`\`powershell
Set-Location FinanceControl.DebtService
dotnet tool restore
dotnet restore FinanceControl.DebtService.sln --locked-mode
dotnet run --project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj
\`\`\`

The local profile uses `http://localhost:5085`.

## Migrations

\`\`\`powershell
dotnet ef migrations add MigrationName \`
  --project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj \`
  --startup-project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj \`
  --output-dir Persistence/Migrations
\`\`\`

## Tests

Tests use EF Core InMemory `10.0.10`. The migration and Npgsql provider are additionally validated against real PostgreSQL through Docker Compose.

\`\`\`powershell
dotnet test FinanceControl.DebtService.sln --configuration Release
\`\`\`

## Continuous integration

The `.github/workflows/ci.yml` workflow runs on pushes and pull requests to `main` and `develop`, and supports manual runs. The pipeline restores locked dependencies, runs Release tests and validates the Debt Service Docker image.

The `.github/workflows/publish-image.yml` workflow publishes a multi-architecture `linux/amd64` and `linux/arm64` image to GHCR when a `v*` tag is created or the workflow is run manually. Publication includes SBOM and build provenance.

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
