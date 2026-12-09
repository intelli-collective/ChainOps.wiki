# Design Documentation

Design is complete and approved (Gate 3, 4 Dec 2026). This page says where each kind of document lives.

## Where things are

| What | Location |
| --- | --- |
| Pre-Development Pack: decisions, conventions, contracts, plan | `docs/predev/` (start at `00-README.md`) |
| Requirements (FR, NFR, business rules, acceptance criteria) | `docs/requirements/` |
| Requirement diagrams (Mermaid `.mmd` sources + notes: workflows, UML sequence, data, state machines, architecture) | `docs/requirements/08-Diagrams/` (register: `Diagram-Register.csv`) |
| Team diagram folders (`activity`, `class`, `er`, `sequence`, `use-case`) | `docs/diagrams/` (currently placeholders) |
| UI design | Figma file, referenced by node IDs in tickets and PRs |
| Proposals and presentations | `docs/proposals/` |
| Phase review handoffs and reviews | `docs/reviews/<issue>/` |

## Pre-Development Pack folders

`01-Decisions` (ADRs, gate reviews, owner questions) · `02-Platform` (conventions) · `03-Shared-Data` (shared tables and enums) · `04-Contracts` (contracts, error codes, jobs and events, permission catalogue) · `05-Security` · `06-AI-Dev-Kit` · `07-Development-Plan` · `08-Review`.

## Which file wins for exact names ("Rule 0", ADR-029)

1. State and enum codes: `03-Shared-Data/Shared-Enums-and-States.md`
2. Types and signatures: `04-Contracts/contracts.d.ts`
3. Queue, audit and notification names: `04-Contracts/Jobs-and-Events.md`
4. Error codes: `04-Contracts/Error-Codes.md`

If one of them contradicts an ADR decision, stop and ask.

## Diagram set

Use-case, activity, sequence, class and ER diagrams answer who/what/when/structure/data. Check arrow direction, include/extend, guards, lifelines, multiplicities and keys, and keep terminology consistent with the Glossary.
