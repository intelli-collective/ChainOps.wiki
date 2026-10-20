# System Architecture

> **Design overview — not an as-built architecture diagram.** Validate deployed technologies against the current architecture decisions and implementation.

```mermaid
flowchart LR
    U[Developers / Reviewers / Admins] --> UI[Web application]
    UI --> API[Backend API and RBAC]
    GH[GitHub webhooks / API] --> API
    API --> DB[(PostgreSQL)]
    API --> Q[Queue]
    Q --> W[Background workers]
    W --> RUN[Isolated build / test / scan runner]
    W --> RPC[EVM RPC / Network]
    API --> RPC
    RPC --> MON[Event monitoring worker]
    MON --> DB
    W --> DB
    API --> N[Notifications / read-only AI]
```

## Architectural principles

- Modular service boundaries with asynchronous long-running jobs.
- GitHub is the source of truth for source code.
- Execute repository code in isolated, temporary environments.
- Build and deploy the exact validated artifact; do not silently recompile on deployment.
- Security scanner outputs and policy decisions are separate concerns.
- Approval and deployment execution are separate processes.
- Webhook delivery, jobs and deployments must handle retries and idempotency.
- Keep private keys and tokens outside untrusted runner environments.
- AI provides advisory, access-controlled assistance, not a release-critical authorization.

## Major module interfaces

M1 supplies build/test artifacts and pipeline evidence to M4; M4 evaluates policies and releases eligible artifacts to M2. M2 deploys contracts and exposes registry records to M3. M3 sends alert events to M5, which owns shared authentication, access controls and notifications.

## Technology status

Tooling and deployment choices should be documented in [[Decisions and Open Questions]] with dates and rationale. The project overview deliberately avoids asserting that specific backend frameworks or hosts are already deployed.