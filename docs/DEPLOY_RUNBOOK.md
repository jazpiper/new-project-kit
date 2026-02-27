# Deploy Runbook (template)

## Pre-deploy
- [ ] `pnpm install`
- [ ] `pnpm lint` (if exists)
- [ ] `pnpm test` (if exists)
- [ ] `pnpm build`
- [ ] Confirm `.env` / secrets are **not** committed

## Deploy
- Target: (Vercel / other)
- Env vars:
  - [ ] set required vars (from `.env.example`)

## Post-deploy smoke
- [ ] Home page loads
- [ ] Core flow check (1–2 steps)
- [ ] Error path check (invalid input)

## Rollback
- Rollback strategy: (previous deployment / revert commit)
- How to verify rollback:
