# LendLoop: Vercel cut over to the Deploy Labs production deployment

Card K-761, 25 November 2026. The card was opened on 24 November after K-758 found that the live
Vercel bundle still called the old Personal-team production deployment. This note covers the
Vercel environment, the redeploy and the live checks. No repo code, schema, data, n8n setting or
Convex deployment changed.

Related notes: `docs/convex-deploy-labs-rebuild-2026-11-24.md` (K-757) and
`docs/convex-deploy-labs-cutover-2026-11-24.md` (K-758).

## What changed

| Vercel variable | Scope | Before | After |
|---|---|---|---|
| `NEXT_PUBLIC_CONVEX_URL` | All Environments | `https://whimsical-barracuda-181.convex.cloud` | `https://calculating-aardvark-636.convex.cloud` |
| `NEXT_PUBLIC_CONVEX_SITE_URL` | All Environments | `https://whimsical-barracuda-181.convex.site` | `https://calculating-aardvark-636.convex.site` |
| `CONVEX_DEPLOYMENT` | Production | not set | `prod:calculating-aardvark-636` |

Each "before" value was read from the project's own Edit dialog after the account email code was
verified. No value was copied from a secret store and none was printed.

The two `NEXT_PUBLIC_*` variables exist once each, scoped All Environments. Editing them changed
every scope; there is no separate Preview or Development copy. `CONVEX_DEPLOYMENT` is a new row
and is Production only, so a preview build can never push Convex production code. Nothing in the
Next.js build reads it (`build` is plain `next build`); it records the deployment the Convex CLI
should target for this project.

The dashboard requires a six-digit code sent by email to the account owner before it will open a
sensitive environment variable, so the edit was made with Brahim present to enter the code.

## Redeploy

| | |
|---|---|
| Source deployment | `lendloop-mt5g78io5` (branch `main`, commit `4bdf874`, 17 November) |
| New deployment | `Bfxb9cibn` (`lendloop-a30txxk7y`) |
| How | Deployments, Redeploy, with "Use existing Build Cache" unchecked |
| Status | Ready, environment Production, marked Current |
| Domains | `lendloop-eta.vercel.app`, `lendloop-git-main-brahim-elghazis-projects.vercel.app`, `lendloop-a30txxk7y-brahim-elghazis-projects.vercel.app` |

A redeploy was required because `NEXT_PUBLIC_*` values are inlined into the client bundle at build
time. Changing the variable alone never reaches the browser. The source commit did not change, so
this is the same code with the new project settings.

## Verification

- `https://lendloop-eta.vercel.app/` answers 200.
- The landing page renders the shelf from Convex: 9 tools (Cordless drill, Circular saw, Extension
  ladder, Impact driver, Pressure washer, Projector, Stand mixer, Tile cutter, Two-person tent) and
  the label "9 tools". Before the cutover the same block said "The shelf could not be loaded",
  because the old production deployment is disabled.
- Of the 14 scripts the live page references, exactly one Convex host appears:
  `calculating-aardvark-636.convex.cloud`. `whimsical-barracuda-181` appears in none of them.
  `happy-otter-123.convex.cloud` still appears, but only inside the Convex client's example error
  message.
- The build changed: 12 of 14 chunk names are shared with the pre-cutover page, and
  `1t84x03kekd3v.js`, the chunk that inlined the old host, is gone.
- A network capture of a fresh landing-page load recorded 30 requests. Every one was same-origin to
  `lendloop-eta.vercel.app` or to `touched-wren-8913.clerk.accounts.dev`. No `.convex` request was
  made at all, so the old host cannot appear in it; the public shelf is server-rendered and the
  Convex client only opens a connection after sign-in.
- A `/dashboard` load redirected to `/sign-in` and requested only Clerk hosts.
- Console showed one error on that load: `https://img.clerk.com/static/google.svg`
  `ERR_SOCKET_NOT_CONNECTED`. The same URL answers 200 when fetched directly, so it was a transient
  browser-network failure, not the deployment.

## Rollback

| Variable | Rollback value |
|---|---|
| `NEXT_PUBLIC_CONVEX_URL` | `https://whimsical-barracuda-181.convex.cloud` |
| `NEXT_PUBLIC_CONVEX_SITE_URL` | `https://whimsical-barracuda-181.convex.site` |
| `CONVEX_DEPLOYMENT` | delete the row; it did not exist before |

Two ways to roll back:

1. Fast: Deployments, `lendloop-mt5g78io5`, Instant Rollback. That serves the old build with the old
   host inlined, and leaves the environment as it is now.
2. Full: restore the two values above, delete `CONVEX_DEPLOYMENT`, then redeploy with the build
   cache unchecked.

The old Personal-team deployments were not touched, so the rollback target still exists.

## Not changed

- Both Convex deployments, their code, environment and data.
- n8n workflows and the `LENDLOOP_CONVEX_SITE_URL` variable, which still names the development
  deployment `famous-dalmatian-208`.
- Clerk, Polar and Resend settings.
- Repo code, schema and seed data. Only this note and one README sentence were written.

## Follow-up

Traffic now lands on `calculating-aardvark-636`, which runs on the Deploy Labs Free plan. Watch
function calls and action compute for the rest of the month, since the old Personal team stopped on
that same allowance.
