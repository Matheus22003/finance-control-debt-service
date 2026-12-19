# Finance Control - Debt Service

[English](README.md) | **Português (Brasil)**

[![CI](https://github.com/Matheus22003/finance-control-debt-service/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Matheus22003/finance-control-debt-service/actions/workflows/ci.yml)

Microserviço responsável por pessoas, amizades, grupos, despesas compartilhadas, divisões, pagamentos, histórico, relatórios históricos e simplificação de transferências. Ele é consumido somente pelo BFF dentro da arquitetura do Finance Control.

## Posição na arquitetura

Este serviço é interno: não emite nem valida JWT e não deve ser acessado por
clientes. O [`finance-control-bff`](https://github.com/Matheus22003/finance-control-bff)
é o único componente público e responsável pela autenticação. O Debt Service mantém
seu próprio banco e nunca acessa o banco do Finance Service.

```mermaid
flowchart LR
    Clients[Web e mobile] -->|HTTPS /api/v1| BFF[BFF: autenticação e autorização]
    BFF -->|HTTP interno| Finance[Finance Service]
    BFF -->|HTTP interno + identidade do usuário| Debt[Debt Service]
    BFF --> BffDb[(PostgreSQL do BFF)]
    Finance --> FinanceDb[(PostgreSQL do Finance)]
    Debt --> DebtDb[(PostgreSQL do Debt)]
```

Cada serviço acessa somente o próprio banco. `X-Finance-Control-User-Id` é um
header interno de escopo do usuário, não uma credencial; a rede deve impedir
acesso direto de clientes a este serviço.

### Mapa do projeto

| Repositório | Papel |
|---|---|
| [`finance-control-frontend`](https://github.com/Matheus22003/finance-control-frontend) | Cliente web Angular |
| [`finance-control-mobile`](https://github.com/Matheus22003/finance-control-mobile) | Cliente nativo Expo |
| [`finance-control-bff`](https://github.com/Matheus22003/finance-control-bff) | API pública e agregação |
| [`finance-control-finance-service`](https://github.com/Matheus22003/finance-control-finance-service) | Receitas, despesas e planejamento |
| `finance-control-debt-service` | Pessoas, amizades, grupos, dívidas, pagamentos e liquidação |
| [`finance-control-infra`](https://github.com/Matheus22003/finance-control-infra) | PostgreSQL, redes, Compose e deploy |
| [`finance-control-docs`](https://github.com/Matheus22003/finance-control-docs) | Contratos, arquitetura e operação |

Use o Compose de `finance-control-infra` para validar a integração com BFF e
PostgreSQL; os endpoints internos de ciclo de vida nunca devem ser publicados.

### Estado operacional atual (18/12/2026)

Na topologia atual de produção a custo zero, o Debt Service roda no ZimaOS com seu próprio banco PostgreSQL `17` local e isolado (`17.12`: `fc_debt`, sem porta `5432` exposta no host). O Neon permanece intacto apenas como reserva e não é o banco primário ativo. O serviço é consumido exclusivamente via BFF pelo cliente web Angular na Vercel e pelo APK Android interno `1.0.1` (`versionCode 6`, validado em Android em 18/12/2026).

## Stack

- .NET `10` (SDK `10.0.301` em [global.json](global.json), runtime ASP.NET Core `10.0.10` no [Dockerfile](Dockerfile))
- Minimal APIs
- Entity Framework Core `10.0.10`
- Npgsql EF Core Provider `10.0.3`
- PostgreSQL
- OpenAPI nativo 3.1
- Scalar e Swagger UI
- ProblemDetails
- Docker

## Modelo

`Debt` representa uma despesa compartilhada e é o aggregate root. Cada dívida possui:

- uma pessoa pagadora;
- uma ou mais participações (`DebtShare`);
- pagamentos aplicados às participações;
- histórico append-only das alterações;
- status `OPEN` ou `PAID`.

A pessoa pagadora pode ou não participar da divisão. Quando participa, sua própria cota já nasce quitada. A soma das cotas deve ser exatamente igual ao valor total.

Uma única pessoa pode ser marcada como `isCurrentUser`. O resumo usa essa pessoa para calcular quanto ela deve e quanto tem a receber.

## Endpoints

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/health` | Estado da aplicação |
| `GET` | `/api/v1/people` | Lista pessoas |
| `GET` | `/api/v1/people/{id}` | Consulta uma pessoa |
| `POST` | `/api/v1/people` | Cria uma pessoa |
| `PUT` | `/api/v1/people/{id}` | Atualiza uma pessoa |
| `DELETE` | `/api/v1/people/{id}` | Exclui uma pessoa sem vínculos |
| `GET` | `/api/v1/friends` | Lista amizades confirmadas |
| `GET` | `/api/v1/friends/requests/incoming` | Lista pedidos de amizade recebidos |
| `GET` | `/api/v1/friends/requests/outgoing` | Lista pedidos de amizade enviados |
| `POST` | `/api/v1/friends/requests` | Envia um pedido de amizade |
| `POST` | `/api/v1/friends/requests/{friendshipId}/accept` | Aceita um pedido de amizade |
| `POST` | `/api/v1/friends/requests/{friendshipId}/reject` | Recusa um pedido de amizade |
| `DELETE` | `/api/v1/friends/{friendUserId}` | Remove uma amizade |
| `GET` | `/api/v1/groups` | Lista grupos do usuário atual |
| `GET` | `/api/v1/groups/{groupId}` | Consulta um grupo |
| `POST` | `/api/v1/groups` | Cria um grupo |
| `PUT` | `/api/v1/groups/{groupId}` | Atualiza um grupo |
| `DELETE` | `/api/v1/groups/{groupId}` | Exclui um grupo |
| `POST` | `/api/v1/groups/{groupId}/members` | Adiciona um membro ao grupo |
| `DELETE` | `/api/v1/groups/{groupId}/members/{memberUserId}` | Remove um membro do grupo |
| `GET` | `/api/v1/debts` | Lista despesas compartilhadas |
| `GET` | `/api/v1/debts/{id}` | Consulta uma despesa |
| `POST` | `/api/v1/debts` | Cria uma despesa e suas cotas |
| `PUT` | `/api/v1/debts/{id}` | Atualiza descrição, categoria e vencimento |
| `DELETE` | `/api/v1/debts/{id}` | Exclui o aggregate |
| `GET` | `/api/v1/debts/summary` | Resumo relativo à pessoa atual |
| `GET` | `/api/v1/debts/reports/overview?from=yyyy-MM-dd&to=yyyy-MM-dd` | Retorna relatório histórico de dívidas por período |
| `GET` | `/api/v1/debts/settlements/simplified` | Sugere transferências líquidas |
| `GET` | `/api/v1/debts/settlements/simplified/transfers` | Lista o plano simplificado ativo |
| `GET` | `/api/v1/debts/settlements/simplified/transfers/pending-confirmation` | Lista transferências aguardando confirmação do usuário |
| `POST` | `/api/v1/debts/settlements/simplified/transfers` | Registra uma transferência sugerida |
| `POST` | `/api/v1/debts/settlements/simplified/transfers/{transferId}/confirm` | Confirma o recebimento |
| `POST` | `/api/v1/debts/settlements/simplified/transfers/{transferId}/reject` | Recusa a transferência e cancela o plano |
| `GET` | `/api/v1/debts/payments/pending-confirmation` | Lista pagamentos de cota aguardando confirmação do credor |
| `GET` | `/api/v1/debts/{debtId}/payments` | Lista pagamentos da dívida |
| `POST` | `/api/v1/debts/{debtId}/shares/{shareId}/payments` | Registra pagamento em uma cota |
| `PUT` | `/api/v1/debts/{debtId}/payments/{paymentId}` | Corrige um pagamento |
| `DELETE` | `/api/v1/debts/{debtId}/payments/{paymentId}` | Remove um pagamento e reabre a dívida quando necessário |
| `POST` | `/api/v1/debts/{debtId}/payments/{paymentId}/confirm` | Confirma o recebimento de um pagamento de cota |
| `POST` | `/api/v1/debts/{debtId}/payments/{paymentId}/reject` | Recusa um pagamento de cota pendente |
| `GET` | `/api/v1/debts/{debtId}/history` | Consulta o histórico da dívida |
| `GET` | `/api/v1/debts/analysis-context` | Calcula totais, vencimentos e concentrações para análise pelo BFF |

Endpoints internos de ciclo de vida e sincronização:

- `GET /api/v1/internal/account-data/deletion-eligibility`: verifica pendências que bloqueiam a exclusão da conta;
- `DELETE /api/v1/internal/account-data`: remove vínculos privados e anonimiza históricos concluídos;
- `PUT /api/v1/internal/user-snapshots/{userId}`: sincroniza o snapshot de nome e e-mail do usuário enviado pelo BFF.

Os endpoints internos recebem o contexto do usuário pelo BFF (`X-Finance-Control-User-Id` nas rotas de dados da conta) e ficam restritos à rede interna no Docker Compose. A remoção da conta é idempotente.

Consulte [FinanceControl.DebtService.http](FinanceControl.DebtService/src/FinanceControl.DebtService/FinanceControl.DebtService.http), o [contrato OpenAPI versionado](openapi/openapi-v1.json) e [Endpoints](FinanceControl.DebtService/src/FinanceControl.DebtService/Endpoints) para detalhes dos payloads e respostas.

Em `Development` e `Testing`, também estão mapeados:

- OpenAPI: `/openapi/v1.json`
- Scalar: `/scalar/v1`
- Swagger UI: `/swagger`

## Contexto analítico de dívidas

O endpoint `/api/v1/debts/analysis-context` calcula de forma determinística a posição do usuário em todas as dívidas acessíveis: total a pagar, total a receber, itens quitados, atrasados, próximos do vencimento e concentração por categoria e grupo. O Debt Service continua responsável por todos os cálculos; o BFF sanitiza o resultado antes de utilizá-lo com qualquer provedor de IA.

## Simplificação de transferências

O serviço calcula o saldo líquido de cada pessoa considerando todas as cotas pendentes. Um algoritmo determinístico combina devedores e credores e produz no máximo `n - 1` transferências para `n` pessoas com saldo diferente de zero.

O cálculo continua sendo uma projeção sem efeitos colaterais. Quando o pagador registra uma sugestão, o serviço cria um plano que guarda uma fotografia das cotas originais e todas as transferências simplificadas necessárias. Cada destinatário confirma o recebimento; somente depois de todas as confirmações o plano distribui os pagamentos entre as cotas originais e quita as dívidas de forma atômica.

Se alguma dívida mudar enquanto o plano estiver ativo, ele é cancelado e deve ser recalculado. Uma recusa também cancela o plano inteiro, evitando liquidação parcial ou saldos inconsistentes.

## Persistência

O schema é controlado por 5 migrations do Entity Framework Core em [Persistence/Migrations](FinanceControl.DebtService/src/FinanceControl.DebtService/Persistence/Migrations). A aplicação executa `Database.MigrateAsync()` ao iniciar fora do ambiente de testes. Em produção, o serviço usa seu banco PostgreSQL `17` local e exclusivo no ZimaOS (Neon preservado apenas como reserva, custo zero).

Variável obrigatória fora de Development:

```text
ConnectionStrings__DebtDatabase
```

Valor local padrão em `appsettings.Development.json`:

```text
Host=localhost;Port=5432;Database=finance_control_debt;Username=debt_app;Password=[redacted]
```

## Autenticação e acesso

O Debt Service não emite nem valida JWT. O BFF permanece como único ponto de autenticação e o serviço fica em rede interna no Docker Compose.

## Observabilidade

Cada requisição recebe um UUID no header `X-Correlation-ID`. O serviço preserva
um valor válido propagado pelo BFF ou gera um novo, devolve-o na resposta e o
inclui nas respostas ProblemDetails. Os logs são emitidos em JSON com o ID de
correlação, método, caminho, status HTTP e duração, sem registrar payloads ou
informações financeiras sensíveis.

## Execução local

O SDK é fixado em `10.0.301` por [global.json](global.json) (`latestPatch`) e a ferramenta `dotnet-ef` em `10.0.10` pelo [manifesto local de ferramentas](FinanceControl.DebtService/.config/dotnet-tools.json).

```powershell
Set-Location FinanceControl.DebtService
dotnet tool restore
dotnet restore FinanceControl.DebtService.sln --locked-mode
dotnet run --project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj
```

O perfil local usa `http://localhost:5085`; o container escuta na porta `8082` (configurada no [Dockerfile](Dockerfile)).

## Migrations

```powershell
dotnet ef migrations add NomeDaMigration `
  --project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj `
  --startup-project src/FinanceControl.DebtService/FinanceControl.DebtService.csproj `
  --output-dir Persistence/Migrations
```

## Testes

A [factory de testes](FinanceControl.DebtService/tests/FinanceControl.DebtService.Tests/DebtServiceApplicationFactory.cs)
substitui PostgreSQL por EF Core InMemory `10.0.10` e ignora a inicialização relacional.
Os testes automatizados com InMemory não validam migrations do PostgreSQL `17` (usado em
produção no ZimaOS, com Neon preservado apenas como reserva), constraints relacionais,
semântica de locks/concorrência, backup/restore ou entrega integrada via BFF. O `/health`
não registra checagens de banco ou dependências em `Program.cs`.

```powershell
Set-Location FinanceControl.DebtService
dotnet restore FinanceControl.DebtService.sln --locked-mode
dotnet test FinanceControl.DebtService.sln --configuration Release --no-restore
```

## Integração contínua

O workflow [ci.yml](.github/workflows/ci.yml) é executado em pushes e pull requests para
`main` e `develop`, além de permitir execução manual. A pipeline valida o snapshot OpenAPI
com oasdiff (bloqueando breaking changes classificadas como erro em PRs cuja base possui
contrato), restaura as dependências pelo lock file, executa os testes em `Release` e
valida a imagem Docker do Debt Service.

O workflow [publish-image.yml](.github/workflows/publish-image.yml) publica
`ghcr.io/matheus22003/finance-control-debt-service` para `linux/amd64` e `linux/arm64`,
com SBOM e proveniência, em pushes para `main`/`develop`, tags `v*` ou execução manual.
`main` e `develop` recebem a tag da branch e `sha-<12 primeiros caracteres>`; tags `v*`
perdem o prefixo `v`; execução manual em outra branch usa `manual-<12 caracteres>`.
O CI e a publicação são workflows separados; a publicação não espera o resultado do
workflow de CI. Não há filtro por caminho: um merge só de README em `main` também pode
publicar uma imagem. Um consumidor com atualização automática pode implantá-la;
publicação, implantação e migração de banco são operações distintas.

## Pacotes com versão direta

Aplicação:

- `Microsoft.AspNetCore.OpenApi` `10.0.10`
- `Microsoft.EntityFrameworkCore` `10.0.10`
- `Microsoft.EntityFrameworkCore.Relational` `10.0.10`
- `Microsoft.EntityFrameworkCore.Design` `10.0.10`
- `Npgsql.EntityFrameworkCore.PostgreSQL` `10.0.3`
- `Microsoft.OpenApi` `2.11.0`
- `Scalar.AspNetCore` `2.16.17`
- `Swashbuckle.AspNetCore.SwaggerUI` `10.2.3`

Testes:

- `Microsoft.AspNetCore.Mvc.Testing` `10.0.10`
- `Microsoft.EntityFrameworkCore.InMemory` `10.0.10`
- `Microsoft.NET.Test.Sdk` `18.8.1`
- `xunit` `2.9.3`
- `xunit.runner.visualstudio` `3.1.5`

## Fontes de versão e contribuição

As versões exatas estão em [global.json](global.json), no
[projeto da aplicação](FinanceControl.DebtService/src/FinanceControl.DebtService/FinanceControl.DebtService.csproj),
no [projeto de testes](FinanceControl.DebtService/tests/FinanceControl.DebtService.Tests/FinanceControl.DebtService.Tests.csproj),
nos respectivos `packages.lock.json` e no [Dockerfile](Dockerfile).
Use PRs para mudanças e execute os checks acima. Alterações de API devem manter o
contrato OpenAPI e o BFF compatíveis. Mantenha `README.md` (inglês) e `README.pt-BR.md`
sincronizados, incluindo comandos, links e diagramas; os dois idiomas devem ser
revisados antes do merge.
