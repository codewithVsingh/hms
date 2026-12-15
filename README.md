# Hospital Management System (OPD-first)

Consolidated Next.js / TypeScript monorepo. Two applications: public hospital website and secure HMS portal. Supabase PostgreSQL/Auth/Storage; Razorpay; portal-only PWA. Fictional Aarogya Care branding until configured. **Development integration baseline; not ready for real patients without staging, clinical/legal/security review and production signoff.**

## Mobile design review (no installation required)

Open `review/HMS_Mobile_Review.html` in a JavaScript-enabled browser and use the View selector. Screenshots in `review/screenshots/` show mobile/desktop renders. The HTML is an offline demo, not a working medical system or installable PWA. See `docs/CURRENT-HANDOVER.md` for details and limitations.

## Run locally

Use Node.js 22 and pnpm 10.11.0. From this folder:

```sh
npm install -g pnpm@10.11.0
pnpm install
pnpm dev
```

Website: `http://localhost:3000`. Portal: `http://localhost:3001/login`. Demo mode requires no database. Use `HMS_DEMO_MODE=true` in portal development; do not expose demo roles in production. Use the example environment files for live integration. The public website stays a normal site. The PWA (manifest, install prompt, service worker) is limited to the portal sign-in page (`/login`) and the signed-in staff workspaces (`/doctor`, `/staff`, `/admin`); booking, My Bookings, cancellation, password recovery and `/patient` are plain web pages. The scope lives in `apps/portal/lib/pwa.ts` and `apps/portal/public/sw.js` and is guarded by `tests/pwa-scope.spec.ts` and `pnpm test:security`. PWA install requires localhost or HTTPS and a supported browser.

## Database

All SQL is included under `supabase/`. Fresh project: apply migrations 001-023 in filename order. A database already at migration 016: only 017-023; at migration 010: only 011-023 (if originals unchanged). Run `supabase/tests/verify_baseline.sql`, `verify_live.sql`, `verify_clinical_notifications.sql`, `verify_cancellation_history.sql` and `verify_duplicates.sql`. Configure initial data with `supabase/setup/01_provision_hospital.sql`. Keep private schema grants restricted. Do not apply optional seed to real hospital. Read `supabase/README.md`.

## Structure

```
apps/website/         Public site, CMS published content, callback form
apps/portal/          Auth, staff/doctor/admin/patient UI, booking, APIs, PWA
packages/ui/          Shared visual components and styles
packages/core/        Domain boundaries (some reserved placeholders)
packages/types/       Shared contracts and demo data
packages/validation/  Shared validation
packages/config/      Shared config notes (placeholder; TS defaults in tsconfig.base.json)
packages/database/    Database access layer notes (placeholder; SQL lives in supabase/)
supabase/migrations/  23 ordered migrations (original 001-016 retained)
supabase/setup/       Initial provisioning template
supabase/tests/       SQL verification scripts
review/               Offline HTML and screenshots
scripts/              Optional QA preview harness
tests/                Security/static and Playwright tests
docs/                 Integration, architecture, API and QA notes
```

## Verification

```sh
pnpm format:check
pnpm lint
pnpm typecheck
pnpm build
pnpm test:contracts
pnpm test:security
pnpm exec playwright install chromium
pnpm test
# Database tests (disposable local PostgreSQL only)
bash supabase/tests/local/run.sh
```

Start with `docs/README.md` (documentation index), `docs/BUSINESS_RULES.md` (how the system behaves) and `docs/PRODUCTION_READINESS.md`. Releases, deployment lanes (website vs portal vs database), environments and service boundaries: `docs/RELEASE-AND-SERVICES.md`. Read `docs/CURRENT-HANDOVER.md` first for the latest additions (bilingual EN/Hindi UI, patient history, booking cancellation and refunds), its limitations and the staging checklist. `docs/OPD-EXPANSION-HANDOVER.md` still covers the earlier baseline: environment setup, API groups and earlier implemented/deferred items. Earlier integration documents are historical. Never connect real clinical records or live payments until verification is complete.
