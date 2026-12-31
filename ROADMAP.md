# Product Roadmap — 20TwentyScore

The scoring engine works and saves to `localStorage`, but `next-auth`, Prisma/Postgres, and
Stripe are already dependencies without (per the README's current feature list) being wired into
any feature yet — the biggest near-term win is finishing that wiring so a match survives past one
browser. Everything below is scored against four jobs:

- **Acquisition** — brings new visitors in
- **Engagement** — deepens a single visit
- **Retention** — earns a repeat visit
- **Fun** — no metric, just delight

Every feature is broken into a **PR sequence** — each step small enough for a human to review in
about 15 minutes. Genuinely atomic changes are left as one PR. Tick a step off once its PR merges.

**Before any of the below:** confirm how much of `next-auth`/Prisma/Stripe is actually wired up
(check `pages/api/`, `prisma/schema.prisma`, and whether a sign-in flow exists) — the steps here
assume they're installed-but-largely-unwired, per the README's current localStorage-only feature
list; adjust if that's stale.

## Now (ship in weeks — reuses existing infra)

### 1. Sign-in — *Retention*
Wire up `next-auth` so a user has an identity to save matches against — the prerequisite for
everything else here.

- [x] **Infra (Mise en Place):** configure a `next-auth` provider (e.g. email or a single OAuth
  provider) and the sign-in page, using the already-installed `@next-auth/prisma-adapter`.
- [x] Session-aware nav (sign in/out state), reusing the existing Emotion styling patterns.

### 2. Save matches to the database — *Retention*
Persist a finished (or in-progress) match to Postgres via Prisma, scoped to the signed-in user,
instead of only `localStorage`.

- [x] Prisma schema/migration for a `Match` model capturing the existing scoring state shape.
- [x] API route to save/load a match by ID, scoped to `req.user`.
- [x] Wire the existing save/load UI to the new API, falling back to `localStorage` when signed out.

### 3. Match history list — *Retention, Engagement*
Once matches are saved server-side (feature 2), a page listing a user's past matches.

- [x] Query: a user's saved matches, most recent first — pure function + tests.
- [x] Match history page rendering the list, linking into each saved match's scorecard.

## Next (this quarter — moderate new build)

### 4. Shareable scorecard — *Acquisition, Fun*
A read-only, public link for a completed match's scorecard — something to send to teammates.

- [ ] A public share-slug field on the `Match` model (from feature 2) — migration + generator
  function + tests.
- [ ] A read-only shared-scorecard page rendering it, no auth required.

### 5. Offline scoring — *Retention, Engagement*
Cricket grounds often have poor signal. A match in progress already auto-saves to `localStorage`, but
the app itself still needs a connection to load. Make it installable and able to open offline.

- [ ] A web app manifest with name, colours and icons (including 192px and 512px), linked from every
  page, so the app can be added to a phone's home screen. Tests included.
- [ ] A small service worker that caches the app shell and the setup, teams, match, scoreboard and
  summary pages, so a match can be started and scored with no signal. Never cache `/api/*` or
  signed-in pages, and make sure a new deploy replaces the old cache. *Check:* load the site, switch
  to airplane mode, then reload mid-match and carry on scoring.

## Yarn 4 migration — *Tech debt*

Yarn 1 is frozen (security fixes only), and Cloudflare Workers Builds defaults to Yarn 4. Until this
is done, a Cloudflare build needs `"packageManager": "yarn@1.22.22"` to stay on Yarn 1. Migrate the repo.
**Wait until the trial run in croydon-chicken-mile has landed cleanly**, then follow the same steps.

- [ ] Switch to Yarn 4 in one PR: `corepack enable` + `yarn set version stable`; add `.yarnrc.yml` with
  `nodeLinker: node-modules` (not Plug'n'Play); set `packageManager` to the exact Yarn 4 version; replace
  glob `resolutions` keys (`**/pkg` → `pkg`); regenerate `yarn.lock`; in CI run `corepack enable`
  before install and change `--frozen-lockfile` to `--immutable`. The lockfile diff is big but mechanical,
  so keep everything else out of this PR. Check that install, build, lint and tests pass locally and on the
  hosting build.
- [ ] Update docs and scripts for Yarn 4 commands (`yarn upgrade` → `yarn up`, README setup steps).

---
*20TwentyScore — product roadmap, 2 September 2026*
