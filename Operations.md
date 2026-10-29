# Running and releasing Taste Duel

Use the [container guide](https://github.com/saimaharana4/taste-duel/blob/main/apps/api/CONTAINERS.md) for exact PowerShell commands, optional ADC mounting and the labelled fixture demo. Standard startup contains web, API, PostgreSQL and a one-shot migration. Default mode disables external providers rather than fabricating live rounds.

Stopping preserves the database volume. Deleting a volume is a separate destructive operation, never a startup repair. Development-only local values must not be reused in shared deployments.

## Production

The canonical app uses [its actual Cloud Run URL](https://tasteduel-web-902056825143.asia-south1.run.app); no purchased domain is claimed. The API is IAM-private; web uses its canonical URI as the token audience. Cookies are host scoped, mutation origins exact and temporary candidate tags/origins removed before public release.

Build from a committed successful-CI source archive and publish immutable digests. Independently review migrations and full-root saved Terraform plans. Test controlled candidates before explicit promotion. A zero-percent tag remains reachable and is not a security boundary; new services start with real allocation under the reviewed IAM boundary.

[Release/recovery tooling](https://github.com/saimaharana4/taste-duel/blob/main/infra/terraform/RELEASE.md) and [execution evidence](https://github.com/saimaharana4/taste-duel/blob/main/infra/migration/production-release-execution-2026-10-28.md) record source, digests, schema and secret versions. A local patch or successful build alone does not establish deployment.

### Verified release — 29 October 2026

| Identity | Deployed value |
|---|---|
| Application source | `99c23fc8824e8588af4e4c794e7683607e18e53c` |
| Source CI | [40843484745 — passed](https://github.com/saimaharana4/taste-duel/actions/runs/40843484745) |
| Web revision | `tasteduel-web-hfs-99c23fc`, 100% |
| API revision | `tasteduel-api-hfs-99c23fc`, 100%, IAM-private |
| API image index | `sha256:86351d5e904cfc37e8f8b9ab8cd5892a8fd774111001b6d3b6d9765676e7ea94` |
| Web image index | `sha256:af8e8fff8e6a9d541c09def47992c3b2afa0f78211c6c06fb957af22025019ad` |
| Schema | `td0011`, unchanged by this release |

The immutable index digests were verified against the actual running Linux/amd64 child manifests. Reviewed candidate and sealing changes preserved existing production traffic until the final traffic-only promotion. No preview tags or temporary origins remain; web targets the canonical API URI and uses that same URI as the ID-token audience. Unauthenticated API requests returned 403 and canonical web/readiness checks passed.

Generation-failure/retry and result-layout repairs are deployed. Synthetic contracts verify error/retry behavior; the original user-reported 503 cause remains unconfirmed. The candidate passed a genuine five-round Qloo/Vertex journey and exact isolated friend replay. After a pause, the source challenge had expired, so the subsequent public replay attempt did not complete. No new generation or evidence extension was used to replace it.

Final reconciliation at 13:19:46 UTC inspected a refreshed full-root plan: all 79 resources were no-ops. SQL, migration job, secret grants, IAM, monitoring and usage limits were unchanged. Previous compatible revisions remain retained; this is not a new claim that active replay or arbitrary schema rollback was rehearsed after this promotion.

## Monitoring and recovery

Readiness checks database/schema and admission without invoking providers. The installed three-region check runs every 900 seconds. A dashboard shows request metrics and sanitized events; an enabled policy creates console incidents. No external recipient or notification-delivery rehearsal is claimed.

Expiry access fails closed before physical purge. Use only the fixed reviewed `purge-expired` operation, inspect backlog and preserve active evidence. Cleanup is bounded manual maintenance, not a recurring scheduler or guaranteed SLA. Backups retain their separate policy.

The completed compatible revision rollback/return preserved history hashes and provider counters. Its game had expired: this proves health, expiry and historical-data preservation, not active replay during rollback. The earlier restore was a scoped in-memory logical restore, not a managed Cloud SQL backup restore or durable full export. Never restore over the live database for a rehearsal.

The carried-forward 28 October forecast was US$88.15 under the approved US$90 envelope through 7 November 2026 10:15 IST, preserving seven backups. This is not a new billing observation or a spending cap. Infrastructure retirement requires a separate reviewed scope and is not performed by local startup commands.
