# Development Workflow

The official rules live in [CONTRIBUTING.md](https://github.com/intelli-collective/ChainOps/blob/HEAD/CONTRIBUTING.md). This wiki page summarizes them for onboarding.

## Current design-phase process

1. Choose assigned repository Issue; move to **In Progress**.
2. Branch from the team-agreed integration branch.
3. Follow `docs/issue-<number>-<module>-<description>`.
4. Commit logical increments: `docs(m1): add pipeline activity diagram`.
5. Push and open a PR with a concise summary and related issue reference.
6. Mark issue **In Review**; request another team member's review.
7. After approval, merge according to the agreed branch policy; verify issue closure and mark **Done**.

## Branch and issue closure caveat

`Closes #4` generally closes Issue #4 automatically only when the qualifying PR merges into the repository **default branch**. Diagram PRs merged to another branch require manual issue handling or separately configured automation. A PR is a distinct GitHub Projects item: filter project Auto-add to `is:issue` if the team wants the board to contain only work items.

## Checklist for finished diagrams

- Editable source stored in repository
- Readable export included as appropriate
- Correct UML/ER notation and multiplicities
- Consistent actors, states, entities, and module boundaries
- Cross-module reviews completed
- PR merged and Issue/Project status checked