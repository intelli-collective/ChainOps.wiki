# Getting Started

Summary of the [README](https://github.com/intelli-collective/ChainOps/blob/HEAD/README.md). If a step differs, the README wins.

## Prerequisites

| Need | Notes |
| --- | --- |
| Node.js | Exact version in `.nvmrc` (24.x) |
| Corepack | 0.37 or newer (`npm i -g corepack@latest`); pnpm is installed from the `packageManager` field, not separately |
| Docker | Engine with the Compose plugin, or Docker Desktop; 8 GB of memory or more |
| Git | Any recent version |

## Run it

Local development always runs in Docker. Node and pnpm on the host are for editors, git hooks and tests.

```bash
git clone https://github.com/intelli-collective/ChainOps.git
cd ChainOps
corepack enable && pnpm install
pnpm chainops:init     # first time only: creates .env with generated secrets
pnpm dev               # full Compose stack with hot reload
```

- Never commit `.env`. Never paste its contents into issues, PRs or chat.
- For GitHub webhooks, create a [smee.io](https://smee.io) channel (one per developer) and set `CHAINOPS_WEBHOOK_PROXY_URL` in `.env`.
- `pnpm dev` starts `web`, `api`, `worker`, `postgres`, `hardhat-node`, a one-shot `migrate` job and the smee client. Ports bind to `127.0.0.1`.
- Open `http://localhost:3000/setup`, enter the setup token from `.env`, create the install's GitHub App, install it on your own test repository and push a commit.
- Stop with `pnpm dev:down`; wipe containers and volumes with `pnpm dev:reset`.

## Common commands

| Command | Purpose |
| --- | --- |
| `pnpm lint` / `pnpm typecheck` | Must pass before every commit |
| `pnpm test` | Unit tests |
| `pnpm test:int` | Integration tests (Docker, Testcontainers) |
| `pnpm test:e2e` | Playwright (stack must be running) |
| `pnpm db:generate --name <name>` / `pnpm db:migrate` | New / apply a Drizzle migration |
| `pnpm openapi:generate` | Regenerate `openapi.json` and `packages/api-client` |

One workspace: `pnpm --filter @chainops/api test`.

## Repository layout

```text
apps/api     NestJS API and worker (second entry point)
apps/web     Next.js web app
packages/    Shared packages (contracts, api-client, config)
infra/       Compose files and init scripts
docs/        Pre-Development Pack, requirements, reviews
```

## Common problems

- `Cannot find module .../pnpm.mjs`: Corepack is too old. Update it and clear `~/.cache/node/corepack/v1/pnpm/<version>`.
- Permission denied on a `node_modules` folder: a container created it as root. Remove it and run `pnpm install` again.
- Port 5432 in use: stop the host Postgres, or change the published port in your local copy of `infra/compose/compose.dev.yaml`.

Only link repositories you own. A laptop install is less isolated than a hosted one.
