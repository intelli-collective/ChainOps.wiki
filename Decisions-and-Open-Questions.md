# Decisions and Open Questions

Decisions are recorded as ADRs in `docs/predev/01-Decisions/ADR/`. Gate 1 (3 Dec 2026), Gate 2 and Gate 3 (4 Dec 2026) were approved by the owner. Labels used in the repository: **DECIDED** · **PROPOSED** · **ASSUMPTION** · **OPEN**.

## Agreed principles

- ChainOps is a DevSecOps and monitoring platform for smart contracts, not a new blockchain. Licence: Apache-2.0.
- Five modules (M1–M5) in one NestJS and Next.js codebase; modules talk only through typed facades.
- One human or system approval per run before deployment; Sepolia and local Hardhat are the targets.
- Untrusted repository code runs only in the rootless sandbox. Keys are used only by the worker's submit handler.
- Every deployment is traceable to source, validation, approval and transaction.
- Git: `main` only, ticket branches, Conventional Commits, no AI attribution (ADR-030).

## ADR register

| ADR | Title |
| --- | --- |
| [ADR-001](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-001-repository-tooling.md) | Repository, package manager, Node, TypeScript, lint and hooks |
| [ADR-002](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-002-backend-nestjs-modules.md) | Backend: NestJS, module mapping, cross-module calls, validation, worker entry |
| [ADR-003](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-003-frontend-nextjs.md) | Frontend: Next.js, route layout, API access, live updates |
| [ADR-004](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-004-orm-and-migrations.md) | ORM and migrations: Drizzle 0.45, ownership, naming, schemas |
| [ADR-005](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-005-ids-time-numbers.md) | IDs, time, numbers and chain identifiers; archive flag |
| [ADR-006](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-006-database-hosting-and-connections.md) | Database hosting and connections: hosted Compose Postgres, Neon dev/demo, profiles, cold start, DB roles |
| [ADR-007](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-007-api-conventions.md) | API conventions |
| [ADR-008](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-008-jobs-pg-boss.md) | Jobs: pg-boss, polling budget, queues, retries, in-transaction enqueue, correlation, job authorization |
| [ADR-009](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-009-config-logging-health.md) | Configuration, logging, health and metrics |
| [ADR-010](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-010-testing.md) | Testing |
| [ADR-011](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-011-ci-images-compose-contract-rule.md) | CI, branch protection, images, Compose, contract-change rule |
| [ADR-012](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-012-hosting-oracle-vps.md) | Hosting on the Oracle VPS: tenancy, reverse proxy/TLS, backups, artifact storage |
| [ADR-013](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-013-licence-apache-2.md) | Licence: Apache-2.0 |
| [ADR-014](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-014-blockchain-library-viem.md) | Blockchain client library: viem |
| [ADR-015](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-015-run-sandbox.md) | Run sandbox: runner images, rootless Docker, hardening, limits, network, checkout, artifact extraction, cleanup |
| [ADR-016](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-016-secrets-and-keys.md) | Secrets and keys: hierarchy, encryption, key generation, App secrets |
| [ADR-017](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-017-signing-and-nonce.md) | Signing boundary, signer checks and nonce coordination |
| [ADR-018](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-018-github-integration-security.md) | GitHub integration security: manifest flow, webhooks, installation tokens |
| [ADR-019](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-019-authentication-sessions-email-signup.md) | Authentication, sessions, email transport, sign-up mode |
| [ADR-020](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-020-authorization.md) | Authorization: permission service, Yes* scope, governance settings PM-only, archive blocking, job re-checks |
| [ADR-021](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-021-audit-integrity-and-untrusted-input.md) | Audit integrity and untrusted-input handling |
| [ADR-022](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-022-governance-run-approval.md) | Governance: one run approval, states and source, auto-approval, reevaluation, policy binding and default |
| [ADR-023](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-023-monitoring-runtime.md) | Monitoring runtime: watcher loop, lifecycle around the Registry, transaction collection |
| [ADR-024](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-024-project-and-org-lifecycle.md) | Project and organization lifecycle: archive orchestration, delete tombstones |
| [ADR-025](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-025-deployment-lifecycle.md) | Deployment lifecycle: attempt boundary, Registry versions, key replacement |
| [ADR-026](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-026-pipeline-rules.md) | Pipeline rules: run and stage status, outcomes, release branch, artifacts, build variables, run notifications, M1↔M4 stage call |
| [ADR-027](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-027-product-rules-findings-invitations-releases.md) | Product rules: findings identity, invitations, releases (plus scope cuts, member removal effects, hide vs disable, dashboard reads) |
| [ADR-028](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-028-audit-and-notification-catalogue.md) | Audit and notification event catalogue additions |
| [ADR-029](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-029-phase-3-reconciliation.md) | Phase 3 reconciliation: naming and small conflicts between ADRs |
| [ADR-030](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-030-git-workflow-main-only.md) | Git workflow v2: main only, a ticket per branch, conventional commits, review by anyone, lead on risky paths |
| [ADR-031](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-031-ai-tooling-plan-mode-first.md) | AI tooling: plan-mode first, one review pass, no agent swarm |

Statuses (accepted, amended, accepted with open parts) are in each ADR's Status section. ADR-029 reconciled naming conflicts; later amendments are noted in the amended ADR itself.

## Open items

| Item | State | Where |
| --- | --- | --- |
| Hosting details: VPS CPU architecture, kernel, cgroup version, shape, hosted domain | OPEN (images are built for amd64 and arm64 meanwhile) | ADR-012, ADR-015 |
| Hosted email provider | OPEN (safe default approved) | ADR-019, OQ-18 |
| Gas-limit cap value | OPEN, M2-owned (safe default exists) | ADR-017 |
| Coverage target (70 % for `domain/` from sprint 3) | ASSUMPTION, review at the sprint-2 retrospective | ADR-010 |
| Neon pg-boss profile values | ASSUMPTION until the pg-boss spike measures them | ADR-008 |
| **Where `repositoryId` comes from before a project exists** | **DECIDED in discussion (PR #402, 9 Dec 2026): the create command should take `githubRepoId`, and `linkRepositoryInTx` creates the repository row.** Needs a contract-change ticket (C-031, `CreateProjectInput`, `projects.schema.ts`, `m5.project.created`, `contracts.d.ts`) owned by the lead. Until it merges, the project wizard cannot create a project from the real repository list. | PR #402, issue #185 |
| Per-module deferred questions | See files | `docs/predev/07-Development-Plan/Deferred-Decisions/M1.md` … `M5.md` |

Check the repository for the latest state before relying on this table.

## How to record a decision

Add or amend an ADR in the repository (a lead path). Use: **Status** (Proposed / Accepted / Superseded), **Context**, **Decision**, **Consequences**, **Evidence** (issue, PR or meeting note). Then update this page.
