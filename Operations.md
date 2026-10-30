# Operations and production

## Local runtime

Use the [container guide](https://github.com/saimaharana4/taste-duel/blob/main/apps/api/CONTAINERS.md) for PowerShell commands, optional ADC mounting and the labelled fixture demo. Standard startup contains web, API, PostgreSQL and a one-shot migration. Default mode disables external providers rather than fabricating live rounds. Stopping preserves the database volume; deleting it is a separate destructive operation.

## Production entry point

Use only the [canonical Taste Duel URL](https://tasteduel-web-902056825143.asia-south1.run.app/). The alternate generated Cloud Run hostname is not in the API's allowed-origin list and can reject session requests. The API is IAM-private; the web service uses its canonical URI as the token audience. Cookies are host-scoped and mutation origins are checked exactly.

## Latest image refresh — 30 October 2026

| Identity | Deployed value |
|---|---|
| Source | `935bd8b2b906fb9275822526faa096023c2cedcb` |
| Application image CI | [Run 41064808398 — passed](https://github.com/saimaharana4/taste-duel/actions/runs/41064808398) |
| Web revision | `tasteduel-web-00016-tf8`, 100% traffic |
| API revision | `tasteduel-api-00018-75l`, 100% traffic, IAM-private |
| Schema | `td0014`, unchanged |
| Reviewed forecast | US$95.38 through 7 November 2026 04:45 UTC, within the approved US$100 ceiling |

This saved-plan refresh updated only the web and API images/revisions. SQL, schema, IAM, secrets, cleanup scheduler and backup policy were unchanged. A fresh-browser check on the canonical origin showed nickname entry, created a guest session successfully and loaded the homepage. The check did not complete a fresh five-round game. The [named-challenges release record](https://github.com/saimaharana4/taste-duel/blob/main/infra/migration/named-challenges-release-2026-10-30.md) contains the earlier feature-release play and replay evidence. The cost figure is a forecast, not an invoice or spending cap.

The immutable image digests, reviewed saved Terraform plan and deployment evidence are retained in the release evidence record. Build from a committed successful-CI source archive, publish immutable digests, independently review migrations and full-root plans, then promote traffic explicitly. A zero-percent tag remains reachable and is not a security boundary.

## Expiry and cleanup

Expiry checks deny access before physical deletion. A dedicated `tasteduel-cleanup` scheduler runs every ten minutes UTC and invokes the bounded cleanup job. The release rehearsal recorded a successful scheduler dispatch with zero expired-budget backlog; the separate manual rehearsal physically deleted expired sessions, challenges, games and dependent rows. Monitor aggregate cleanup outcomes and backlog, and investigate failed runs. Console alert policies exist; external notification delivery has not been demonstrated. Backup retention remains separate from live-row cleanup.

Use only the fixed reviewed `purge-expired` operation for manual recovery. Preserve active evidence and inspect the backlog before running it. Never delete a database volume or restore over the live database as a routine repair.

## Earlier release evidence

The [29 October release record](https://github.com/saimaharana4/taste-duel/blob/main/infra/migration/production-release-execution-2026-10-28.md) and the dated [named-challenges release record](https://github.com/saimaharana4/taste-duel/blob/main/infra/migration/named-challenges-release-2026-10-30.md) retain their original source, schema, test and recovery boundaries. Earlier revisions remain historical records; the table above identifies the currently promoted app images.
