# Modules and Responsibilities

| Module | Responsibility | Main interfaces |
| --- | --- | --- |
| **M1 — Pipeline & Execution** | GitHub connection, webhook processing, pipeline runs, isolated build/test execution, artifacts and logs | M4 security scanning / release evidence; M5 identity and permissions |
| **M2 — Blockchain Deployment & Registry** | Requests, eligible artifact selection, signing/submission, transaction reconciliation and registry | M4 approval gate; M1 artifact; M3 registered-contract feed |
| **M3 — Monitoring, Events & Alerts** | Monitoring subscriptions, log indexing, ABI decoding, alert rules, acknowledgements and resolution | M2 registry; M5 notification services |
| **M4 — Security & Governance** | Slither findings, security reports, release policy, review and approvals | M1 pipeline evidence; M2 eligibility enforcement; M5 RBAC |
| **M5 — Platform, Access & AI** | Authentication, solo/team workspaces, projects, membership, RBAC, notifications, read-only AI help | Shared capabilities for M1–M4 |

Module ownership refers to **design and implementation responsibility**, not isolated databases or five separate deployable applications. Shared entities and cross-module boundaries require review by both affected owners.

## Current OOAD task distribution

Each module initially has two GitHub Issues:

1. **Workflow diagrams:** use-case, activity and sequence diagrams.
2. **Structural/data diagrams:** class and ER diagrams.

Find the actual issue IDs in the [Issues list](https://github.com/intelli-collective/ChainOps/issues); don't assume issue numbers from an example.