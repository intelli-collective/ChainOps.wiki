# Development Workflow

Official rules: [CONTRIBUTING.md](https://github.com/intelli-collective/ChainOps/blob/HEAD/CONTRIBUTING.md) and [ADR-030](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/01-Decisions/ADR/ADR-030-git-workflow-main-only.md). This page summarises them. AI coding agents also follow [AGENTS.md](https://github.com/intelli-collective/ChainOps/blob/HEAD/AGENTS.md).

## Branches

- `main` is the only long-lived branch. There is no `dev` branch. Never push to `main` and never force-push it.
- One ticket = one branch = one pull request.
- Branch from the latest `main`, named `<issue-no>-<short-slug>` (3–5 words, no prefix), e.g. `123-verify-webhook-signatures`.

## Commits

`<type>(<scope>): <description>`: imperative, lower case, no full stop, at most 72 characters, footer `Refs #<issue>`.

- Types: `feat fix refactor test docs chore ci build perf style revert`
- Scopes: `m1 m2 m3 m4 m5 platform contracts web db infra docs deps`
- Commit when one coherent step builds and passes lint and typecheck (for example table + migration, or service + unit tests).
- Never use `--no-verify`. Never rewrite history that is on `main`.
- Review fixes use `git commit --fixup <sha>`, then autosquash before re-requesting review.
- No AI attribution: no `Co-Authored-By` for an AI tool, no "Generated with" lines, no session links. CI (`commit-hygiene`) enforces this.

## Pull requests

1. Open a **draft** PR to `main` after the first commit. Title uses the commit format. Body uses the PR template and contains `Closes #<n>`.
2. Aim for under about 600 changed lines.
3. The module owner approves every PR of their module. The lead approves lead paths (contracts, migrations, platform, `docs/predev`, `.github`, agent files). CODEOWNERS enforces both.
4. The author merges with **Rebase and merge** once checks are green and approval is in.
5. `Closes #n` closes the issue when the PR merges, because `main` is the default branch.

## Before asking for review

`pnpm lint && pnpm typecheck` must pass. Check the [Definition of Done](https://github.com/intelli-collective/ChainOps/blob/HEAD/docs/predev/06-AI-Dev-Kit/Definition-of-Done.md): permission check, archived-project test, delivered-twice test for job handlers, audit event, no secrets, names from the four "Rule 0" files.

## Stop and ask

Raise a question on the ticket or PR and wait when a change would touch a contract, a shared table or enum, a security design, another module's folder, or add a dependency no ADR names. Contract changes need the provider and consumer owners and the lead.

## Review handoff

For medium and large tickets, lead-path and security tickets, the author writes `docs/reviews/<issue>/handoff.md` and a reviewer writes `docs/reviews/<issue>/review.md` with PASS, PASS WITH WARNINGS or FAIL. Both are committed on the ticket branch (ADR-031).

## Tickets

All tickets are listed in `docs/predev/07-Development-Plan/tickets.json` (human view `Tickets.md`) and exist as GitHub issues. Test names start with the acceptance criterion ID, e.g. `[AC-M4.4.F02-02]`.
