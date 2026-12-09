# New Project Kit

A lightweight starter kit for spinning up many small projects quickly with consistent:

- project docs (briefs, runbooks, checklists)
- safe defaults (secrets, rollback, minimal ops)
- one-command scaffolding (non-interactive)

This repo is *not* a framework — it's a repeatable workflow.

## Quick start

All generators create projects under:

- `~/project/<your-app>` (configurable via `PROJECTS_ROOT`)

### Webapp: Vue + Vite + TS + Tailwind

```bash
cd /path/to/new-project-kit
./bin/new-webapp-vue my-vue-app
```

### Webapp: Next.js + TS + Tailwind (App Router)

```bash
./bin/new-webapp-next my-next-app
```

### Node CLI: TypeScript

```bash
./bin/new-cli-node my-cli
```

### API: FastAPI

```bash
./bin/new-api-fastapi my-api
```

### Skip installing dependencies

```bash
./bin/new-webapp-next my-next-app --no-install
```

## What it generates

Every scaffold includes:

- `.github/workflows/pr-brief.yml` — generates `PR_BRIEF.md` artifact on PR
- `.github/workflows/predeploy-check.yml` — predeploy checks + `DEPLOY_REPORT.md` artifact

- `docs/PROJECT_CHARTER.md` — 1-page charter
- `docs/DEPLOY_RUNBOOK.md` — deployment checklist/runbook
- `docs/RELEASE_CHECKLIST.md` — QA release checklist
- `docs/OBSERVABILITY.md` — minimal analytics/events baseline
- `.env.example` — example env vars only (no secrets)

## Philosophy

- Draft-first: start with a brief; iterate in small slices.
- Safe-by-default: never commit secrets; prefer reversible changes.
- Ship small: one core flow before expanding scope.
