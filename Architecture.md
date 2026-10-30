# Architecture

Taste Duel combines a public web experience with an authoritative API and guest-scoped storage. The curator runs inside the application; it does not require a separate agent service.

```mermaid
flowchart LR
    Player[Player] --> Web[Next.js web]
    Web -->|same-origin gateway| API[FastAPI]
    API --> DB[(PostgreSQL)]
    API --> Curator[Bounded Vertex AI curator]
    Curator --> Tools[Typed Qloo tools]
    Tools --> Qloo[Qloo search and ranking]
    Curator --> Validator[Deterministic pool validation]
    Validator --> DB
```

| Component | Role |
| --- | --- |
| **Next.js and TypeScript** | Interface, navigation, sharing controls and same-origin API forwarding. |
| **FastAPI and Pydantic** | Guest sessions, game preparation, answer acceptance, discovery saves and challenge endpoints. |
| **Qloo integration** | Resolves supported favourites and supplies normalized cultural ranking evidence. |
| **Vertex AI curator** | Selects a bounded supported strategy and responds to validation feedback. |
| **Deterministic game logic** | Validates the pool, delivers rounds, records answers, calculates scores and freezes challenge replay. |
| **PostgreSQL** | Stores guest-scoped games, evidence, saves and challenges with ownership controls. |

Only the current playable round is sent before the answer; private ranking and future-round data stay on the server. Accepted answers and advancement have retry protections, and solo adaptation selects from an already validated pool. Friend replay preserves the creator's delivered comparisons, order and sides.

The production design uses a public web service, an IAM-private API, Cloud SQL and server-side secret references. The repository also contains the local runtime, contracts, infrastructure and verification tooling. [Browse the repository](https://github.com/saimaharana4/taste-duel) | [Run locally](https://github.com/saimaharana4/taste-duel/blob/main/apps/api/CONTAINERS.md)
