# Decisions and Open Questions

Use this page to separate **agreed requirements** from **proposals** and **unresolved architecture decisions**.

## Agreed design principles

- ChainOps is a smart-contract DevSecOps and monitoring platform, not a new blockchain.
- The system follows five agreed functional modules (M1–M5).
- Every deployment must be traceable to source, validation, approvals and transaction history.
- Untrusted repository code must not run directly in the main API process.
- Security scan results, policy decisions and deployment approvals are separate concepts.
- Solo development and team workspaces are supported in the intended experience.
- Team workspace self-approval is controlled by an explicit privileged setting.

## Architecture decision register (to fill in)

| ID | Decision | Status | Owner | Rationale/link |
| --- | --- | --- | --- | --- |
| ADR-001 | Frontend framework | Verify latest team decision | Team | Link PR/meeting record |
| ADR-002 | Backend framework | Verify latest team decision | Team | Link PR/meeting record |
| ADR-003 | Repository and deployment layout | Verify latest team decision | Team | Link PR/meeting record |
| ADR-004 | PostgreSQL and object/artifact storage | Verify latest team decision | Team | Link PR/meeting record |
| ADR-005 | Diagram integration/default branch policy | Needs explicit confirmation | Team | Affects `Closes #N` behavior |
| ADR-006 | GitHub Projects PR-to-issue status automation | Not verified as configured | Team | Requires workflows / possible GitHub Action |

> Update statuses only when the decision is recorded and approved. Some earlier project documents include alternatives that may have since been superseded.

## Suggested decision format

**Title:** Choose [technology / policy]  
**Status:** Proposed / Accepted / Superseded  
**Context:** The requirement and constraints  
**Decision:** What was chosen  
**Consequences:** Tradeoffs, dependencies and risks  
**Evidence:** GitHub issue, PR, discussion or meeting note