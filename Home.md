# ChainOps Wiki

**ChainOps** is an open-source (Apache-2.0) DevSecOps platform for Solidity smart contracts. A GitHub push starts a pipeline run (build, test, Slither, policy). After one approval the contract is deployed (local Hardhat or Sepolia), registered, watched and audited. Accounts, organizations, projects, roles and permissions sit underneath.

> **Project status (December 2026):** the design phase is finished. The Pre-Development Pack was approved on 4 Dec 2026 and the team is building module by module, targeting `v0.1.0` (core flow end to end). This wiki is a summary for onboarding. The repository is the source of truth: when the two disagree, the repository wins.

## Start here

- [[Getting Started]]: run the stack locally
- [[Project Overview]]: purpose, journey, audiences
- [[System Architecture]]: stack, components, principles
- [[Modules and Responsibilities]]: what M1–M5 own, and where their code lives
- [[Development Workflow]]: tickets, branches, commits, pull requests, reviews
- [[Design Documentation]]: requirements pack, diagrams, Figma
- [[Decisions and Open Questions]]: ADR-001…031 and open items
- [[Glossary]]

## Related links

- [Repository](https://github.com/intelli-collective/ChainOps) · [Issues](https://github.com/intelli-collective/ChainOps/issues) · [Pull requests](https://github.com/intelli-collective/ChainOps/pulls)
- [README](https://github.com/intelli-collective/ChainOps/blob/HEAD/README.md) · [CONTRIBUTING](https://github.com/intelli-collective/ChainOps/blob/HEAD/CONTRIBUTING.md) · [SECURITY](https://github.com/intelli-collective/ChainOps/blob/HEAD/SECURITY.md)
- [Pre-Development Pack](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/00-README.md)

## Documentation policy

Decisions, conventions and contracts live in `docs/` in the repository. The wiki summarises them and links back. When a decision changes, update the wiki page in the same review cycle.
