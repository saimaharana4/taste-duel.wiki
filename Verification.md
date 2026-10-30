# Verification and evidence boundaries

## Current production refresh — 30 October 2026

Application source `935bd8b2b906fb9275822526faa096023c2cedcb` passed [source CI run 41064808398](https://github.com/saimaharana4/taste-duel/actions/runs/41064808398) and is serving at 100% on web revision `tasteduel-web-00016-tf8` and private API revision `tasteduel-api-00018-75l`. The canonical origin is [tasteduel-web-902056825143.asia-south1.run.app](https://tasteduel-web-902056825143.asia-south1.run.app/).

The post-promotion fresh-browser check confirmed the nickname-entry screen, successful guest-session creation and homepage response. The favicon endpoint also returned successfully. This limited smoke check did not replay all five rounds or a friend challenge after the image refresh. The user's separate earlier confirmation that friend replay worked and the detailed feature-release checks remain tied to the earlier immutable feature release; see the [dated production record](https://github.com/saimaharana4/taste-duel/blob/main/infra/migration/named-challenges-release-2026-10-30.md).

The application refresh changed the two service images/revisions only. Schema `td0014`, SQL, IAM, secret grants, cleanup schedule and backup policy were unchanged. The alternate generated Cloud Run hostname is not an approved session origin and can fail during session creation; use the canonical regional URL above.

## Feature-release evidence

The named-challenge release record documents genuine Qloo/Vertex five-round play, isolated fixed replay, shared verdict, discovery save, session recovery, revocation and privacy checks, each within that release's recorded scope. It also records physical deletion of expired sessions, challenges, games and dependent rows, and a successful scheduled cleanup dispatch. These results are not recast as new tests of the later image refresh.

Earlier quality samples and performance measurements are bounded technical samples, not universal coverage, field p75/LCP, or a load-tested p95. CI uses synthetic provider contracts and does not establish human discovery value.

## Still unproven

No structured, consent-based human playtest results have been recorded; discovery value remains unmeasured. Native screen-reader/zoom testing, managed Cloud SQL backup restore and external notification delivery remain unrehearsed. Automated axe checks do not replace human accessibility evaluation. Forecasted cost is not actual billing.

An LLM-only baseline can suggest familiar connections and plausible explanations. Taste Duel freezes the ordering returned for a specific Qloo request, validates comparisons and replays those exact answers. The curator contributes bounded strategy choice; deterministic services retain authority over winners. This is a design distinction, not a controlled performance experiment.
