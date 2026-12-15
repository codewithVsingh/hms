## What changed and why

## Release lane (tick everything this PR touches)

- [ ] Website only (`apps/website`)
- [ ] Portal only (`apps/portal`)
- [ ] Shared package (`packages/*`): **deploys BOTH website and portal**
- [ ] Database migration (`supabase/migrations`): additive only, applied to staging first
- [ ] CI / tooling / docs only (no deployment)

## Cross-service safety

- [ ] No change to a frozen contract (public RPCs, `/api/public/inquiry` body, portal URL paths used by the website, `/api/v1..v3`) — or a new version was added alongside the old one
- [ ] No environment variable added/changed — or the change is listed below for each Vercel project (website vs portal) and environment (staging vs production)
- [ ] No server secret added to the website project
- [ ] Rollout order if more than one lane: database -> portal -> website

## Rules, docs and tests

- [ ] If a business rule changed or was added: `docs/BUSINESS_RULES.md` updated (rule + decision log)
- [ ] Database change is a **new** migration (applied migrations are never edited) and `docs/DATABASE_ARCHITECTURE.md` lists it
- [ ] Tests added or updated (`supabase/tests/local` for database rules, `tests/*.spec.ts` for screens)
- [ ] `docs/IMPLEMENTATION_TRACKER.md` and any affected docs (roles, API, environment variables) updated
- [ ] No secrets, real patient data or production credentials in the change

## Verification

- [ ] `pnpm format:check && pnpm lint && pnpm test:contracts && pnpm test:security && pnpm typecheck && pnpm build`
- [ ] Playwright (`pnpm test`) or a note on why it is not needed
- [ ] After staging deploy: `post-deploy-smoke` workflow passed

## Env / rollout notes
