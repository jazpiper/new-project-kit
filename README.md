# New Project Kit

A lightweight starter kit for spinning up many small projects quickly with consistent:

- project docs (briefs, runbooks, checklists)
- safe defaults (secrets, rollback, minimal ops)
- one-command scaffolding (non-interactive)

This repo is *not* a framework — it's a repeatable workflow.

## Quick start

### 1) Create a new Vue+Vite+TS+Tailwind webapp

```bash
cd /home/ubuntu/project/new-project-kit
./bin/new-webapp-vue my-app
```

This will create:
- `/home/ubuntu/project/my-app` (new repo)
- a working Vite app (`vue-ts` template)
- Tailwind wired up
- `docs/` runbooks + templates copied in
- initial git commit

## What it generates

- `docs/PROJECT_CHARTER.md` — 1-page charter
- `docs/DEPLOY_RUNBOOK.md` — deployment checklist/runbook
- `docs/RELEASE_CHECKLIST.md` — QA release checklist
- `docs/OBSERVABILITY.md` — minimal analytics/events baseline
- `.env.example` — example env vars only (no secrets)

## Philosophy

- Draft-first: start with a brief; iterate in small slices.
- Safe-by-default: never commit secrets; prefer reversible changes.
- Ship small: one core flow before expanding scope.
