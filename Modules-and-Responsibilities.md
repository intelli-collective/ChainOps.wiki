# Modules and Responsibilities

| Module | Responsibility | Backend folder | Web folder | DB schema |
| --- | --- | --- | --- | --- |
| **M1 — Pipeline & Execution** | GitHub connection, webhooks, pipeline runs, isolated build/test, artifacts, logs, project setup steps | `apps/api/src/modules/m1-pipeline/` | `apps/web/src/features/m1-pipeline/` | `pipeline` |
| **M2 — Deployment & Registry** | Deployment requests, signing and submission, reconciliation, Contract Registry | `…/m2-deployment/` | `…/m2-deployment/` | `deploy` |
| **M3 — Monitoring & Alerts** | Watcher, event decoding, alert rules, acknowledge/resolve | `…/m3-monitoring/` | `…/m3-monitoring/` | `monitor` |
| **M4 — Security & Governance** | Slither findings, release policy, run approvals, reevaluation | `…/m4-governance/` | `…/m4-governance/` | `governance` |
| **M5 — Platform & Access** | Authentication, organizations, projects, members, roles and permissions, invitations, notifications, audit | `…/m5-platform/` | `…/m5-platform/` | `platform` |

Shared infrastructure (`apps/api/src/platform/`, `packages/*`, `infra/`, `docker/`, `.github/`) belongs to the lead and owns no tables. `src/platform/` (shared code) is not the same as `modules/m5-platform/` (the M5 business module).

## Rules between modules

- No access to another module's tables, repositories, services or internal folders. Use its `public/` facade, typed in `packages/contracts/src/<provider>/`.
- Each module folder has its own `AGENTS.md` with local rules.
- Each module has an owner who approves its PRs; owner names are in [AGENTS.md section 2](https://github.com/intelli-collective/ChainOps/blob/HEAD/AGENTS.md).

## Main interfaces

| Provider | Consumer | What |
| --- | --- | --- |
| M1 | M5 | Project setup steps (repository list, release-branch check, link repository, initial config, first run) used by `createProject` |
| M1 | M4 | Stage results and findings input |
| M4 | M2 | Approval gate: a run must be approved before deployment |
| M2 | M3 | Registry feed of deployed contracts |
| M3 | M5 | Alerts for notification delivery |
| M5 | all | Permission service, audit, notifications |

Exact signatures are in `docs/predev/04-Contracts/` (`contracts.d.ts`, `Contract-Catalogue.md`).
