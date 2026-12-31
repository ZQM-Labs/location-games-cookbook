# Location Games Cookbook — design safe checkpoint and geofenced quest mechanics

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs</strong><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A **location games cookbook** for quest design: checkpoints, geofenced objectives, kit-gated content, and leaderboards. This is the cookbook only ZQM Labs could write — practical patterns for games played in real places, drawn from the Hunt for Wisps style of play: small quests, seasonal editions, and family-friendly objectives. Examples use synthetic coordinates and synthetic players only. Never commit real player data, precise private locations, credentials, or telemetry.

## Purpose and scope

design safe checkpoint and geofenced quest mechanics This repository documents reusable game-development patterns and their evidence boundaries; it is not a complete production game or release certification.

## Status

**Status:** Active, public — first executable pattern available. The pattern list distinguishes implemented content from planned work.

**What this repository is:** Location-game design patterns — quest progression, geofencing, kit gating, safety, and seasonal leaderboards.

**What it contributes:** Part of the ZQM Labs game-development portfolio. It complements, rather than duplicates, the ZQM Computing geospatial cookbook series: this repository focuses on player experience and operational rules for games played in real places.

**Quality bar:** Examples should be runnable, deterministic where possible, explicit about assumptions, and honest about client-side limitations. Automated checks cover only configured paths and environments; passing them is not production certification.

## Who this is for

Designers and developers building location-based games, especially family-friendly quests in public, accessible places.

## Prerequisites

- A web game client with map and geolocation support
- Node.js 20+ for the checkpoint example tests
- Synthetic quest content for examples (no real player data or private places)
- A backend for kit access and durable leaderboards if running gated or scored quests (see the [PocketBase Cookbook](https://github.com/ZQM-Labs/pocketbase-cookbook))

## Quickstart

Run the implemented checkpoint example tests:

```sh
cd examples/01-checkpoint-quest
npm test
```

The implementation has no third-party dependencies. See the [checkpoint recipe](examples/01-checkpoint-quest/README.md) for browser integration, result statuses, limitations, and safety guidance.

## Examples / Patterns

### 01 — Checkpoint quest (implemented)

[Open the checkpoint recipe](examples/01-checkpoint-quest/). Includes ordered-stop foundations, great-circle distance, accuracy thresholds, explicit error states, deterministic tests, browser integration, and safe fallback guidance.

### 02 — Freshness-aware geofenced objective (implemented helper)

The checkpoint recipe now includes `geofence.js`, which rejects stale and future-dated fixes before delegating to the existing distance/accuracy evaluator. It includes deterministic tests for fix freshness and documents retry/fallback behavior. This is a client-side evaluation helper, not proof of physical presence or authorization.

### 03 — Kit-gated content (planned)

Purchase-to-unlock flow with server-side authorization boundaries and replay-safe unlock operations.

### 04 — Seasonal leaderboard (planned)

Season windows, server-side score validation, closing behavior, and privacy-aware rankings.

## Repository layout

```text
location-games-cookbook/
├── .github/workflows/examples.yml
├── examples/
│   └── 01-checkpoint-quest/
│       ├── checkpoint.js
│       ├── checkpoint.test.mjs
│       ├── geofence.js
│       ├── geofence.test.mjs
│       ├── package.json
│       └── README.md
├── README.md
└── LICENSE
```

## Engineering and safety principles

- Treat geolocation as a fallible sensor, not a source of truth.
- Explain location permission requests and provide retry and approved manual-recovery paths.
- Never rely on client-side checks to authorize paid content, prizes, or durable score changes.
- Use public, permitted, accessible locations; do not encourage trespass or unsafe movement.
- Minimize precise location collection, avoid unnecessary retention, and use synthetic data in examples.
- Pin dependencies only when a pattern actually needs them; document tested versions and reproduce commands.
- State what was tested. Do not imply runtime or production validation from documentation-only review.

## Roadmap

1. Add an executable browser geolocation adapter example covering permission denial, timeout, unavailable fixes, retry behavior, and accessible manual fallback; keep it separate from the pure evaluator and never treat fallback as proof of presence.
2. Add a kit-gated content example that demonstrates server-side authorization and replay-safe unlocks.
3. Add a seasonal leaderboard example with server-side score validation, close times, and privacy controls.
4. Expand CI to validate Markdown links and every new executable pattern as the cookbook grows.

## Validation

The `examples.yml` workflow runs Node.js 20 tests for the dependency-free checkpoint example. The tests cover great-circle distance/checkpoint decisions, freshness and future-timestamp rejection, accuracy thresholds, malformed input/configuration, and antimeridian handling. They do not test browser geolocation permissions, real device accuracy, indoor positioning, venue conditions, player behavior, or server-side authorization. The recipe's 0,0 target and fixture positions are synthetic; a passing test does not establish field readiness.

## Coordinate reference systems and spatial semantics

The checkpoint helper accepts geographic latitude/longitude values and calculates great-circle distance in metres. The example uses a synthetic target at 0,0; it is not a real venue or player location. Keep browser coordinate fields mapped explicitly (`latitude` → `lat`, `longitude` → `lng`), validate finite ranges, and preserve the reported accuracy and timestamp. Browser geolocation requires a secure context (HTTPS or localhost) and user permission. A distance threshold and reported accuracy are estimates, not a guarantee of physical presence; GPS drift, multipath, indoor conditions, and device differences require field testing. If coordinates are transformed or stored elsewhere, state the CRS/SRID and conversion explicitly.

## Data provenance and licensing

The current example and tests use synthetic coordinates and no real player records, location telemetry, or venue dataset. Never commit real player locations, precise private venue coordinates, credentials, or telemetry. If a deployed game collects location, document purpose, consent, collection interval, retention, access, deletion, and any third-party location processing. Repository code and fixtures are MIT-licensed; browser/platform APIs and any external map data retain their own terms.

## Performance and operational limits

The implementation performs local distance/freshness checks and has no network dependency. CI does not measure GPS acquisition time, battery impact, device accuracy, indoor performance, or large-scale concurrent check-ins. The sample radius (30 m) and maximum accuracy (50 m) are demonstration parameters, not universal defaults. Tune them through field tests on representative devices and venues, with a safe retry/manual fallback path.

## Security

**Client-side geofence checks are not authorization.** A player can alter browser code or fabricate coordinates. Never use this result alone to unlock paid content, grant prizes, or make durable leaderboard changes; the server must independently validate protected actions. Explain location permission requests and provide a safe retry or organizer-approved manual fallback. Minimize collection and retention of precise location data, avoid logging raw coordinates, protect any backend submissions, and treat client timestamps/accuracy as untrusted inputs.

## Relationships

- **Player runtime:** [quest-player](https://github.com/ZQM-Labs/quest-player) is the browser player; this cookbook provides a reusable client-side checkpoint reference, not a server authorization implementation.
- **Content format:** [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) defines pack validation; passing pack validation does not validate real-world geofencing.
- **Operations:** [organizer-toolkit](https://github.com/ZQM-Labs/organizer-toolkit) documents host-run event and QR-kit procedures; manual location fallback must follow venue/game rules.
- **Playtest evidence:** [playtests](https://github.com/ZQM-Labs/playtests) holds version-specific field evidence; test exact devices and venue conditions before release.

## Maintenance

Maintained independently by ZQM Labs. The example uses dependency-free JavaScript and Node.js 20 for tests. Revalidate coordinate range handling, timestamp freshness, distance calculations, and field thresholds whenever the helper changes. Do not promote planned kit-gating or leaderboard patterns without their own implementation and validation evidence.

## Contributing

Contributions should include a runnable example or a clearly scoped design recipe, exact test commands, synthetic data, known limitations, and a short safety/privacy review. Keep changes focused and avoid presenting planned patterns as implemented.

Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Platform APIs and external map data retain their own terms.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
