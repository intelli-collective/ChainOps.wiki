# System Architecture

Decided in ADR-001…031 (see [[Decisions and Open Questions]]). Implementation is in progress: this page describes the target the team is building.

## Stack (ADR-001…011)

pnpm monorepo · Node 24 · TypeScript strict ESM · NestJS (`apps/api`, worker as a second entry point) · Next.js (`apps/web`) · Drizzle ORM · PostgreSQL 18 · pg-boss queue · viem · Hardhat · Slither · Docker Compose.

```mermaid
flowchart LR
    U[Users] --> WEB[Web: Next.js]
    WEB --> API[API: NestJS, permission checks]
    GH[GitHub webhooks and App] --> API
    API --> DB[(PostgreSQL: one schema per module)]
    API -->|same transaction| Q[pg-boss queue]
    Q --> W[Worker: same codebase]
    W --> RUN[Rootless Docker runner: build, test, Slither]
    W --> SIGN[Signer: submit handler only]
    SIGN --> RPC[Hardhat node / Sepolia RPC]
    W --> WATCH[Watcher loop]
    WATCH --> RPC
    W --> DB
```

## Principles

- **Modular monolith.** Five modules with separate folders and DB schemas. They talk only through typed `public/` facades defined in `packages/contracts` (lint-enforced).
- **Fixed contracts.** Changes to contracts, shared tables, shared enums, queue payloads, audit actions or error codes need the owners' approval (ADR-011).
- **Transactional outbox.** A business change, its audit event and its jobs commit in one transaction. No network call inside a transaction.
- **Untrusted code is sandboxed.** Repository code runs only in containers built by one M1 function, with no user-controlled fields, limits and no secrets.
- **Signer isolation.** Keys are used only by M2's submit handler in the worker, never in an API controller.
- **Every route is guarded** with a permission action or is explicitly public; every job handler re-checks permission.
- **Money and chain numbers** are `bigint` in code and decimal strings in JSON.
- **Idempotency.** Webhooks, jobs, and create requests (Idempotency-Key) tolerate retries.
- **Deploy what was validated.** The approved artifact is deployed, not recompiled.

## Module interaction (summary)

M1 produces runs, artifacts and stage results. M4 evaluates policy and owns the run approval. M2 deploys approved artifacts and owns the Registry. M3 watches registered contracts and raises alerts. M5 owns accounts, organizations, projects, permissions and notifications. See [[Modules and Responsibilities]].

## Hosting

Local development: Docker Compose. Hosted: an Oracle Cloud VPS behind a reverse proxy with TLS (ADR-012); Neon is used for dev/demo databases (ADR-006). Some hosting details (VPS shape, domain, email provider) are still open.
