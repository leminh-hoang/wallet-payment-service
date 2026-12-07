# ADR-0001: Start as a modular monolith

<!-- AI-added: written by AI from Hoang's decisions on 2026-12-07; he reviews the content. -->

- Status: Accepted
- Date: 2026-12-07

## Context

The service moves money: top-up, P2P transfer and withdrawal through a mock bank gateway. A transfer must write the transaction, two ledger entries and the idempotency record atomically, with the source wallet row locked. One developer builds and runs the whole project. The architecture must keep money operations correct and simple, while leaving a path to split parts later.

## Decision

We will build one Spring Boot application with one PostgreSQL database (a monolith), split into modules with clear boundaries:

| Module | Owns | Does |
|---|---|---|
| `user` | `USER` | register, login, JWT |
| `wallet` | `WALLET`, `LEDGER_ENTRY`, `TRANSACTION`, `IDEMPOTENCY_KEY` | top-up, transfer, withdrawal, balance, history |
| `gateway` | no tables | calls the mock bank; the only place to change when a real bank is added |

Rules:

- Packages are split by module first (`user`, `wallet`, `gateway`), then by layer inside each module (`api`, `application`, `domain`, `infrastructure`).
- A module calls another module only through its public service. For example, `wallet` asks the `user` service whether a user exists; it never uses `UserRepository` or the `User` entity.

## Alternatives considered

- **Monolith without modules** (packages by layer only: `controller`, `service`, `repository` shared by everything). Fastest at the start, but the code becomes tangled and is hard to split later. Rejected.
- **Microservices from the start** (for example `user-service` and `wallet-service`, each with its own database). Rejected because:
  - one developer would have to run and deploy several services, databases and pipelines;
  - a transfer could no longer use one ACID database transaction across two databases; it would need a saga or an outbox and handling of partial failures;
  - one request would cross several services, so logs are spread out, tracing is needed, and every network call can time out or fail.
- **Splitting `wallet` further** into `ledger` and `payment`. Clearer boundaries, but more interfaces, and one database transaction would have to cover both modules. Not needed at this stage.

## Consequences

- Easier: one deployment, one database, ACID transactions for every money operation, simple local setup and tests.
- Harder: module boundaries are kept by convention, so code review must check them. <!-- AI-added: later, a test (ArchUnit or Spring Modulith) can check the boundaries automatically. -->
- Revisit (split a module into its own service) when:
  - a separate team needs to own one module;
  - one module takes much more load than the others, for example `gateway` connecting to several real banks;
  - one module needs to be deployed much more often than the rest.
