# Project Audit

I reviewed my project materials and kept this audit at portfolio level. I use **Verified** for details I confirmed in the project or tested myself, **Partially Verified** when some implementation details are not described here, and **Unknown** when I do not have enough evidence to state a fact.

## Findings

| Area | Status | What I can confirm |
|---|---|---|
| Production hosting | Verified | I run KavCraft production on a VDS. |
| Active server build | Unknown | I do not identify an active Purpur/Paper build because my project materials do not establish the production build reliably. |
| Skyblock platform | Verified | I use BentoBox with BSkyBlock. |
| Custom development | Partially Verified | I developed custom BentoBox addons and built the mining progression and Öz system; I keep private implementation code out of this portfolio. |
| Economy | Partially Verified | I built the island-scoped Öz system myself and keep it distinct from primary money, Maden Öz, and KavCoin. This portfolio does not describe every balance flow or conversion. |
| Rank hierarchy | Unknown | I do not publish a VIP group hierarchy as a confirmed structure. |
| Performance | Verified | I tested KavCraft on my VDS with 100 concurrent players while maintaining 20 TPS. |
| KavCraft Radio | Verified | I built and run my custom game-to-browser radio system on my VDS. |

## System overview

I build KavCraft around BentoBox and BSkyBlock, with custom addons, third-party plugins, scripts, and player-facing features. My mining system has 14 upgrade steps, and my Farmer system has 10 levels. I describe the four economy value types separately because I do not claim that they are interchangeable.

See [Architecture](ARCHITECTURE.md), [Custom Systems](CUSTOM_SYSTEMS.md), [Economy](ECONOMY_SYSTEM.md), and [Performance](PERFORMANCE.md) for the details I include in this portfolio.

## Security and privacy

I keep credentials, access details, production settings, databases, player and world data, logs, and server backups out of the public repository. I do not publish private authentication or network settings.