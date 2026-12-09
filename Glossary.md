# Glossary

| Term | Meaning in ChainOps |
| --- | --- |
| **Artifact** | Versioned output of compilation, especially ABI, bytecode and build metadata |
| **ABI** | Application Binary Interface used to encode calls and decode blockchain logs |
| **Pipeline run** | One execution of checks for a particular repository revision |
| **Commit SHA** | Git identifier of the exact code revision being validated |
| **Slither** | Solidity static analyzer used to produce security findings |
| **Policy gate** | Rules determining whether a release can continue toward deployment |
| **Deployment request** | Proposed release of an eligible artifact to a target network/environment |
| **Approval** | Recorded authorization decision by a permitted reviewer |
| **RPC** | Protocol interface used to communicate with an EVM node or provider |
| **Contract registry** | ChainOps record of deployed addresses, networks and source/artifact links |
| **Monitoring cursor** | Saved blockchain position from which monitoring resumes |
| **Alert** | Recorded condition triggered by blockchain events/activity |
| **Notification** | Message sent to a user about an alert or other platform event |
| **RBAC** | Role-based access control for workspaces, projects and sensitive actions |

## Platform and process terms

| Term | Meaning in ChainOps |
| --- | --- |
| **ADR** | Architecture Decision Record in `docs/predev/01-Decisions/ADR/` |
| **Rule 0** | ADR-029 rule naming the four files that win for exact names (enums, types, jobs/events, error codes) |
| **Module (M1–M5)** | One of five business modules, each with its own folders and DB schema |
| **Facade** | The `public/` interface through which one module is used by another; types live in `packages/contracts` |
| **Contract (C-nnn)** | A numbered cross-module interface in the Contract Catalogue |
| **Run approval** | The single human or system decision that lets a run proceed to deployment |
| **Environment** | A deployment target of a project: local Hardhat or Sepolia |
| **Release branch** | The branch a run must come from to be releasable; `main` |
| **Outbox / in-transaction enqueue** | Writing the business change, audit event and job in one DB transaction |
| **pg-boss** | PostgreSQL-backed job queue used for the worker |
| **Idempotency-Key** | Request header that makes a retried create call safe |
| **Signer** | Component that signs transactions; used only by M2's submit handler in the worker |
| **Sandbox / runner** | Rootless Docker container in which repository code is built and tested |
| **githubRepoId** | GitHub's stable numeric repository ID, returned by M1's repository list |
| **Sepolia / Hardhat node** | Public Ethereum test network / local development chain |
| **Wei** | Smallest ether unit; `bigint` in code, decimal string in JSON |
| **Handoff / review** | `docs/reviews/<issue>/handoff.md` and `review.md` written around a ticket's PR |
| **Definition of Done** | Checklist every ticket must meet before merge |
