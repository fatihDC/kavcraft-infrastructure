# Project Audit

## Scope

This is a high-level summary based on a read-only review of the documentation/backup copy plus owner-confirmed VDS information. It is not a security assessment. **Verified** means supported by reviewed files or explicitly confirmed by the owner; **Partially Verified** means some implementation or measurement detail is not in the public record; **Unknown** means evidence was unavailable; **Recommended** describes future work.

## Findings

| Area | Status | Summary |
|---|---|---|
| Production hosting | Verified (owner-confirmed) | KavCraft production runs on a VDS. |
| Production engine build | Partially Verified | The separate backup contains Purpur and Paper artifacts; exact VDS build is not stated in this public record. |
| Skyblock | Verified | BentoBox and BSkyBlock configuration/addon artifacts are present in the backup. |
| Runtime/deployment details | Partially Verified | VDS hosting is confirmed; Java version, deployment tooling, and release workflow are private or undocumented here. |
| Custom development | Partially Verified | Source exists for KavCraft BentoBox addons and selected tools; other private components are not in the backup. |
| Economy | Partially Verified | Four distinct value types are referenced; not all ledgers or relationships are public. |
| Rank model | Unknown | Complete permission inheritance and VIP hierarchy were not established. |
| Performance | Verified (owner-confirmed) | VDS load test: 100 concurrent players while maintaining 20 TPS. Method and conditions are not included in this record. |
| KavCraft Radio | Verified (owner-confirmed) | Custom KavCraft system runs on the VDS and provides in-game/browser linking, channel selection, and playback controls. Its implementation is private. |

## Architecture and systems

The production server runs on a VDS. A separate backup copy is used for basic maintenance and documentation; it contains more than one server artifact and does not by itself identify the exact active VDS build. The system is built around BentoBox/BSkyBlock, third-party plugins, KavCraft-specific addons/tools, and scripts.

The mining interface presents 14 upgrade entries and Farmer configuration has 10 progression levels. The VDS load test and custom radio system are owner-confirmed. Other source/configuration details are described in [Architecture](ARCHITECTURE.md) and [Custom Systems](CUSTOM_SYSTEMS.md).

## Security and privacy

This portfolio excludes production settings, credentials, access details, databases, player/world data, logs, and transfer snapshots. The separate backup copy contains private operational material and is not a publication source. Specific authentication, network, or credential settings are intentionally not described.

## Performance and deployment

The confirmed VDS load-test result is 100 concurrent players at 20 TPS; see [Performance](PERFORMANCE.md). Detailed VDS release, staging, and rollback procedures are not included in the public record. The exact production engine build and Java runtime are also not stated here.

## Recommended next steps

- Add test duration, workload mix, monitoring method, and hardware context if approved for publication.
- Confirm the exact VDS software build and Java runtime before listing versions.
- Keep future public updates free of private settings and access details.