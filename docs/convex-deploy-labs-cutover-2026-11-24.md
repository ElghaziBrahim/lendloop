# LendLoop cutover to Deploy Labs: n8n and local env

Card K-758, 2026-11-24. The rebuild itself is in
`docs/convex-deploy-labs-rebuild-2026-11-24.md` (K-757). This note covers the n8n base URL, the
manual workflow run, `.env.local` and the README. The old Personal-team deployments were not
touched, no Vercel setting changed, and the HMAC secret and the workflow JSON were not edited.

## New deployments

| Environment | Deployment | API URL | HTTP actions URL |
|---|---|---|---|
| Development | `famous-dalmatian-208` | https://famous-dalmatian-208.convex.cloud | https://famous-dalmatian-208.convex.site |
| Production | `calculating-aardvark-636` | https://calculating-aardvark-636.convex.cloud | https://calculating-aardvark-636.convex.site |

## n8n base URL

n8n Cloud stores the Convex origin in one place: the Global Variable
`LENDLOOP_CONVEX_SITE_URL`, read by every Code node as `$vars.LENDLOOP_CONVEX_SITE_URL` (the
self-hosted path is `$env`). All three workflows are active and no node hardcodes a Convex host;
the only literal URL in any of them is `https://api.resend.com/emails`.

| | Value |
|---|---|
| Before | `https://pastel-anaconda-291.convex.site` (old dev) |
| After | `https://famous-dalmatian-208.convex.site` (new dev) |
| Stored length | 40 characters, matching the new origin |

The variable already pointed at the old **development** deployment, so the cutover replaced the
host and kept the environment. The demo Vercel frontend runs against the production deployment,
so n8n's overdue pull and the demo frontend name different environments. That split predates this
card; pointing n8n at `calculating-aardvark-636` instead is a one-variable change if the manager
wants it.

The HMAC secret was not changed. The run below proves it matches: a signed `GET /n8n/overdue`
returned 200 from the new dev.

## Manual run

`LendLoop · Overdue reminders` (`Wmc94pYPpYftB7EA`), executed by hand from the daily trigger on
2026-11-24 16:50:57 UTC. Execution 42:
`https://lendloopbrahim.app.n8n.cloud/workflow/Wmc94pYPpYftB7EA/executions/42`.

| Node | Result |
|---|---|
| Every day at 09:00 | ran |
| Build overdue request | signed `GET https://famous-dalmatian-208.convex.site/n8n/overdue` |
| Fetch overdue loans | 200, `{asOf: "2026-11-24", count: 3, loans: [...]}` |
| Prepare reminders | 1 new reminder (the other two keys are in workflow static data) |
| Send reminder | **failed**, Resend 422 |
| Build write-back | not reached |
| Write back to Convex | not reached |

The pull reached the new site and returned the new dev's three overdue loans. The old dev is
disabled, so the 09:00 runs on 22-24 November all failed at this same node; the 16:50 run is the
first since 21 November to get a 200 from it.

### The Resend block

The one pending reminder is for the seed loan on the Impact driver, due 2026-11-21, whose
borrower was `maya.chen@example.com` at the time (since changed to `delivered@resend.dev`; see
Follow-up 1). Resend rejects `example.com` recipients at the API:

```
422 Invalid `to` field. Please use our testing email address instead of domains like
`example.com`. See our documentation for more information.
```

A failed send stops the workflow before `Build write-back`, so this run wrote nothing back. This
is a Resend policy against the seed data, not a property of the new deployment, and it would have
failed the same way on the old one. The other two reminder keys are already in the workflow's
static data, so this was the only prepared item. Neither the workflow nor the seed rows were
changed to work around the block; the write-back was proven with a node-level test instead.

## Write-back proof on the new dev

The workflow could not reach `Write back to Convex` because the send failed first, so the node was
executed on its own with pinned test input, which is the normal n8n way to test one step:

1. Opened the failed execution in the editor (`/workflow/Wmc94pYPpYftB7EA/debug/42`).
2. Pinned the `Send reminder` output to one synthetic item, `{"id": "test-writeback-1795540000"}`.
   No email was sent; the item only gives the next node something to iterate.
3. Ran `Build write-back`. It used the real `Prepare reminders` item and produced the real signed
   request: `https://famous-dalmatian-208.convex.site/n8n/reminder-result`, idempotency key
   `overdue-reminder:j97b75gq905h6tpjrvedvj50ms8j7rxj:2026-11-21`, body and HMAC headers.
4. Pinned that output and ran `Write back to Convex` twice.

| Run | HTTP | Response body |
|---|---|---|
| 1 | 2xx (200) | `{"ok":true,"duplicate":false,"reminderId":"jd7by0ng2rs122z8ed45xvgs858jtzas","eventId":"j575fe1bf20k60mg96rg6ra8m98jv7ap"}` |
| 2 | 2xx (200) | `{"ok":true,"duplicate":true,"reminderId":"jd7by0ng2rs122z8ed45xvgs858jtzas","eventId":"j575fe1bf20k60mg96rg6ra8m98jv7ap"}` |

Both calls carried the same body and the same timestamp/signature, seconds apart. The HTTP Request
node completes only on a 2xx answer; the earlier Resend 422 is proof that a non-2xx would have
failed it. The second answer reused the first `reminderId` and `eventId`, and the database holds
exactly one `reminders` row (`jd7by0ng2rs122z8ed45xvgs858jtzas`, attempts 1) and one
`automationIdempotency` row (`jx79z52sz632fxn4xz323ggwe98jtna7`) for that key.

The pins were removed after the test. The workflow's `pinData` is empty again and nothing was
published.

The project's own live check also passed against the same endpoints, with the secret read through
the CLI (never printed):

```
node scripts/mock-n8n-receiver.mjs --convex-site https://famous-dalmatian-208.convex.site

PASS unsigned /n8n/overdue: expected 401, got 401 (missing_timestamp)
PASS signed /n8n/overdue: expected 200 + loans[], got 200 (3 overdue)
PASS reminder-result replay: first duplicate=false, second duplicate=true, reminderId matched=true
```

That check added one `check-<timestamp>-<pid>` reminder row, like the one already in the dev data
from the earlier run of the script (`check-1794656797246-2525066`). Dev now holds five reminder
rows and three idempotency rows: the original three and one, plus one from each write test.

## Local env

`.env.local` now names the new dev deployment:

```
CONVEX_DEPLOYMENT=dev:famous-dalmatian-208 # team: deploy-labs, project: lendloop
NEXT_PUBLIC_CONVEX_URL=https://famous-dalmatian-208.convex.cloud
NEXT_PUBLIC_CONVEX_SITE_URL=https://famous-dalmatian-208.convex.site
```

`npx convex env get N8N_HMAC_SECRET` resolves against `famous-dalmatian-208` from this file, which
is how the live check above read the secret. No other line changed.

## README

Added a "Current deployments" table under "Live demo" naming both Deploy Labs deployments, their
API and site URLs, the fact that `.env.local` selects the dev deployment, and that n8n reads its
base URL from the Global Variable.

## Not changed

- HMAC secret: untouched in n8n and on both deployments.
- Workflow JSON: no node, connection or setting edited; the three workflows are still active.
- n8n variables other than `LENDLOOP_CONVEX_SITE_URL`: untouched.
- Vercel, Clerk, Polar, Resend: untouched.
- Old deployments: not read or written by this card.

## Follow-ups found

1. **The send still fails on the seed borrower.** `Write back to Convex` is proven, but the full
   scheduled run stops at `Send reminder` because Resend rejects `example.com`. Until the seed
   borrower carries a sendable address, the daily 09:00 run on this deployment keeps failing on
   the same loan, because a failed send never records its static-data key. The write test wrote
   the reminder row for that loan with `status: "sent"` although no email left Resend; the row is
   a record of the write-back only. Resolved on 2026-11-25 by K-765: both seed users now use
   `delivered@resend.dev`, and a manual run (execution 48) sent the reminder and wrote back
   successfully.
2. ~~**The live Vercel site still calls old prod.**~~ Resolved on 2026-11-25 by K-761: the Vercel
   env now names `calculating-aardvark-636` and the site serves it; see
   `docs/convex-deploy-labs-vercel-cutover-2026-11-25.md`.
3. n8n and the demo frontend point at different LendLoop environments (see above).
