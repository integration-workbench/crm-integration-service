# CRM Integration Service

Spring Boot (Java 21) service that retrieves contacts from Salesforce (JWT bearer) and HubSpot (OAuth refresh token) and returns them in one normalized `ContactRetrievalResponse`. It is read-only. Port 8080. [record-service](../record-service) consumes it.

## Layout

- `crm/salesforce` and `crm/hubspot`: one package per provider, each with `mapper`, `model` and `response` subpackages.
- `crm/response`: the shared response contract (`contacts`, `totalAvailable`, `hasMore`, `continuationToken`).
- `config/`: application and HTTP client configuration.
- `src/test` has connector tests per provider.
- `hubspot-app/` is a HubSpot project template. Its own `CLAUDE.md` and `AGENTS.md` come from the template and do not apply to the Java service.

## Commands

```sh
./mvnw spring-boot:run     # needs the SF_* and HS_* environment variables (see README)
./mvnw test
```

CI runs `./mvnw --batch-mode --no-transfer-progress test` on JDK 21. Use `.\mvnw.cmd` in Windows PowerShell.

## Conventions

- The endpoints (`GET /salesforce/contacts`, `GET /hubspot/contacts`) are read-only. Do not add CRM write operations without discussing the design first.
- Pagination uses the provider's continuation value. Keep `totalAvailable` independent of the current page size.
- The Salesforce connector uses the `instance_url` from the token exchange to choose the API host.
- Salesforce signing files live outside the repository (`.secrets/crm-integration-service/` under the JVM `user.home`).

## Working agreements

- Explain your reasoning and discuss design choices before changing code. Make small changes that are easy to review, and ask before editing files.
- Review honestly: point out bugs, missing tests and risky assumptions.
- Never read, print, edit or commit secrets (`*.env` files, `.secrets/`, signing keys). Keep credentials out of the repository.
- Keep the README accurate when behavior changes, and describe only what is built and tested.
- Branches are named `KAN-<number>-short-description`; commit messages usually start `KAN-<number> - `. Changes reach `master` through pull requests.
