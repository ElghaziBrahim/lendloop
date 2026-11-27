# LendLoop on the Deploy Labs team: dev and prod rebuilt

Card K-757, 2026-11-24. The two old Personal-team deployments stay untouched as the rollback.
Nothing in n8n, Vercel or `.env.local` changed in this card, and no schema or feature changed in
the repo.

## New deployments

| Env | Deployment | API URL | HTTP actions URL | Project |
|---|---|---|---|---|
| dev | `famous-dalmatian-208` | https://famous-dalmatian-208.convex.cloud | https://famous-dalmatian-208.convex.site | `deploy-labs/lendloop` (3501435) |
| prod | `calculating-aardvark-636` | https://calculating-aardvark-636.convex.cloud | https://calculating-aardvark-636.convex.site | `deploy-labs/lendloop` (3501435) |

Both are the default dev and default production deployment of the project. n8n calls the
`.convex.site` origin of the deployment it is pointed at.

## Code

Dev was pushed from repo `main` at `4bdf874` with a clean `convex/` tree and
`npx tsc -p convex/tsconfig.json --noEmit` passing. Its function spec is deep-equal to the old
dev `pastel-anaconda-291`: 38 entries, made of 18 queries, 17 mutations, 1 action and 2 HTTP
actions.

Prod was pushed from `b7d0b69`, the commit the old prod `whimsical-barracuda-181` was running.
Its function spec is deep-equal to the old prod: 36 entries, made of 18 queries, 15 mutations,
1 action and 2 HTTP actions.

The old prod was one commit behind the old dev. `4bdf874` adds two internal mutations
(`loans.markOverdue`, `maintenance.pruneAutomation`) and the cron schedule that calls them.
Pushing `main` to prod would have produced a spec that is a superset of the old prod, so this
card rebuilt prod at the commit it actually served. Moving prod to `main` is a normal
`convex deploy` later, outside this card.

| Measure | New dev | New prod |
|---|---|---|
| `function-spec` entries | 38 | 36 |
| Queries | 18 | 18 |
| Mutations | 17 | 15 |
| Actions | 1 | 1 |
| HTTP actions | 2 | 2 |

Codegen was disabled during both pushes so the tracked `convex/_generated` files were not
rewritten. One temporary deploy key per deployment did the two pushes; both keys were deleted
afterwards.

## Environment variables

Both old deployments list the same four names. Each was copied from its own old deployment to
its new counterpart through the CLI, then read back and compared byte for byte inside the
script. No value was printed, echoed or written to the repo.

| Name | New dev matches old dev | New prod matches old prod |
|---|---|---|
| `ADMIN_EMAILS` | yes | yes |
| `CLERK_JWT_ISSUER_DOMAIN` | yes | yes |
| `N8N_HMAC_SECRET` | yes | yes |
| `N8N_REQUEST_WEBHOOK_URL` | yes | yes |

The new deployments list exactly these four names and nothing else.

## Data

Each snapshot export was imported with `--replace-all` after the code push. Each new deployment
was then exported again with `--include-file-storage`; both re-exports hold the same 17 archive
members as their source, and every member is byte-identical. That covers every table's
`documents.jsonl`, `_tables` and `_storage`.

| Table | Old dev | New dev | Old prod | New prod |
|---|---|---|---|---|
| `automationEvents` | 5 | 5 | 3 | 3 |
| `automationIdempotency` | 1 | 1 | 0 | 0 |
| `loans` | 6 | 6 | 3 | 3 |
| `reminders` | 3 | 3 | 0 | 0 |
| `requests` | 11 | 11 | 3 | 3 |
| `tools` | 13 | 13 | 10 | 10 |
| `users` | 4 | 4 | 4 | 4 |
| **Documents** | **43** | **43** | **23** | **23** |
| Stored files | 0 | 0 | 0 | 0 |

## Signed smoke call

Both deployments were called with a real HMAC-SHA256 signature over
`${timestamp}.` in `x-lendloop-timestamp` and `x-lendloop-signature`, using each deployment's
own `N8N_HMAC_SECRET` read from the deployment and never printed.

| Deployment | Valid signature | Body | Invalid signature |
|---|---|---|---|
| `famous-dalmatian-208` | 200 | `{asOf: "2026-11-24", count: 3, loans: [...]}`, `count === loans.length`, 10 loan fields | 401 `{"error":"unauthorized","reason":"signature_mismatch"}` |
| `calculating-aardvark-636` | 200 | `{asOf: "2026-11-24", count: 0, loans: []}` | 401 `{"error":"unauthorized","reason":"signature_mismatch"}` |

## Old deployments unchanged

The old dev and old prod were only read. Their `function-spec` outputs hash identical before and
after this card, and their four env var names are unchanged. No code, env var or data was written
to either.

## Boundary kept by this card

No n8n or Vercel change, no edit to the old deployments, no schema or feature change in the repo,
no secret value printed. `.env.local` still names the old dev deployment on purpose; K-758 owns
the n8n and local env cutover.
