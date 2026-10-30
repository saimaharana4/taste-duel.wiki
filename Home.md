# Taste Duel

[Play Taste Duel](https://tasteduel-web-902056825143.asia-south1.run.app/), read the [Devpost project overview](https://devpost.com/software/taste-duel), or start with [Playing](Playing).

One favourite. Five duels. Your move. Taste Duel turns Qloo's cultural rankings into a prediction game: choose a music artist or film, predict which of two cultural connections Qloo ranked higher, reveal the evidence, and save something worth exploring. Then poke a friend with the same five frozen comparisons and see how your predictions stack up.

Qloo supplies request-specific ranking evidence. A bounded Vertex AI curator helps construct a supported journey; deterministic services retain authority over eligible rounds, answers, scoring and replay. A score measures prediction performance, not who has better taste.

## Current production release — 30 October 2026

The public web app is [live here](https://tasteduel-web-902056825143.asia-south1.run.app/). This regional URL is the canonical origin for session creation and shared links. The alternate generated Cloud Run hostname is not configured as an app origin and can fail when starting a session.

Web and private API are serving source `935bd8b2b906fb9275822526faa096023c2cedcb` at 100% traffic (`tasteduel-web-00016-tf8` and `tasteduel-api-00018-75l`). [Application image CI passed](https://github.com/saimaharana4/taste-duel/actions/runs/41064808398). This refresh changed the two service images/revisions; it did not change schema, IAM, SQL, cleanup scheduling or secret grants. The existing named-challenge schema is `td0014`.

After promotion, a fresh-browser check confirmed the nickname entry, successful guest-session creation and homepage response on the canonical origin. Earlier feature-release play and friend-replay evidence is documented in the [dated release record](https://github.com/saimaharana4/taste-duel/blob/main/infra/migration/named-challenges-release-2026-10-30.md); it is not a claim that a full game was replayed after this image refresh. [Operations](Operations) and [Verification](Verification) distinguish those checks and evidence boundaries.

| Guide | Purpose |
|---|---|
| [Playing](Playing) | Nicknames, solo rounds, discoveries and friend challenges |
| [Architecture](Architecture) | Modules, contracts, curation and authoritative gameplay |
| [Security](Security) | Secrets, privacy, answer isolation and source rights |
| [Operations](Operations) | Production identity, cleanup, release and recovery |
| [Verification](Verification) | Checks performed and limits of the evidence |

The source is MIT licensed; font notices remain separate. [Asset rights](https://github.com/saimaharana4/taste-duel/blob/main/third_party/README.md).

These guides describe the maintained product and runtime. Dated audit and migration records retain their original evidence boundaries.
