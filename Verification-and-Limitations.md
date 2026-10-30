# Verification & Limitations

Taste Duel's repository includes automated checks for API contracts, PostgreSQL constraints and guest isolation, retries and recovery, frozen friend replay, browser interactions, responsive layouts, accessibility scans, and secret scanning. The [CI workflow](https://github.com/saimaharana4/taste-duel/actions/workflows/ci.yml) shows the checks and their latest results. CI uses synthetic provider contracts; a green run is not by itself a live-provider or production-deployment check.

Recorded release evidence includes genuine Qloo/Vertex play and isolated friend replay, plus cleanup and recovery checks. Those observations are scoped to the releases and circumstances in which they were recorded; they do not establish that every favourite, device or future deployment has been tested. See [History & Release Notes](History-and-Release-Notes) for dated evidence.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/saimaharana4/taste-duel/assets/visuals/verification-limitations.png" alt="Automated synthetic-provider checks, recorded live release checks, and open human or operational checks are distinct forms of evidence with different limits." width="100%"></p>

## Known limits

- Qloo coverage varies by seed. Some favourites cannot produce a valid five-round journey.
- Scores measure prediction performance, not quality of taste. Replays permit prior knowledge and repeated attempts.
- Native share destinations depend on the device and browser. Automated browser checks do not prove every mobile share sheet.
- Automated accessibility checks do not replace native screen-reader and zoom evaluations.
- Structured, consent-based human playtesting and its discovery outcomes have not been established in the recorded evidence.
- A managed Cloud SQL backup restore and external notification delivery remain unrehearsed in the recorded evidence.
- A model/tool call or a valid pool does not by itself establish that an agent correction improved discovery.

[Repository verification guide](https://github.com/saimaharana4/taste-duel/blob/main/src/guide/verification.md) | [History & Release Notes](History-and-Release-Notes)
