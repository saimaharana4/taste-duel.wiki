# Taste Duel documentation

[Play Taste Duel](https://tasteduel-web-902056825143.asia-south1.run.app) or start with [Playing](Playing).

Taste Duel turns Qloo’s request-specific cultural ranking into a five-round prediction game. Qloo supplies the evidence, a bounded Vertex curator constructs the journey, and deterministic services control the answers. Prediction correctness is game performance; only the selected favourite and explicitly saved discoveries are user-selected signals.

## Current release — 29 October 2026

Application source `99c23fc8824e8588af4e4c794e7683607e18e53c` is deployed on `tasteduel-web-hfs-99c23fc` and `tasteduel-api-hfs-99c23fc`, each at 100% traffic. The API remains IAM-private; preview tags and temporary origins are removed. [Successful source CI](https://github.com/saimaharana4/taste-duel/actions/runs/40843484745).

The candidate completed genuine Qloo/Vertex five-round play and exact friend replay before promotion. A later public replay attempt could not complete because that challenge had expired; no second game was generated to replace its evidence. The original reported 503 cause remains unconfirmed. The final refreshed infrastructure plan showed all 79 resources unchanged. [Release details and limits](Operations).

| Guide | Purpose |
|---|---|
| [Playing](Playing) | The question, reveals, discoveries and fixed friend replay |
| [Architecture](Architecture) | Modules, contracts, generation and authoritative transactions |
| [Security](Security) | Secrets, privacy, answer isolation and source rights |
| [Operations](Operations) | Local setup, immutable release and recovery boundaries |
| [Verification](Verification) | Actual checks, sample limitations and pending human validation |

The source is MIT licensed; font notices remain separate. [Asset rights](https://github.com/saimaharana4/taste-duel/blob/main/third_party/README.md).

These guides describe the product and maintained runtime. Dated audit and migration records retain their original evidence boundaries. Source fixes awaiting publication are not treated as deployed functionality.
