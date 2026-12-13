# Project Audit

I reviewed my project materials and kept this audit at portfolio level. I use **Verified** for details I confirmed in the project or tested myself, **Partially Verified** when some implementation details are not described here, and **Unknown** when I do not have enough evidence to state a fact.

## Findings

| Area | Status | What I can confirm |
|---|---|---|
| Production hosting | Verified | I run KavCraft production on a VDS. |
| Active server build | Verified | I run Purpur 26.2, build 2612, on KavCraft. |
| Skyblock platform | Verified | I use BentoBox with BSkyBlock. |
| Custom development | Verified | I have developed or customized features across many plugins, and the custom systems described here run on my production VDS. I distinguish my additions from third-party plugin bases and keep private source code out of this portfolio. |
| Economy | Verified | I keep primary money, Öz, Maden Öz, and KavCoin as separate value systems, each with its own market or trade flow. I do not present them as a shared balance or claim that every value can be exchanged for another. |
| Rank hierarchy | Unknown | I do not publish a VIP group hierarchy as a confirmed structure. |
| Performance | Verified | I tested KavCraft on my VDS with 100 concurrent players while maintaining 20 TPS. |
| KavCraft Radio | Verified | I built and run my custom game-to-browser radio system on my VDS. |

## System overview

I build KavCraft around BentoBox and BSkyBlock, with custom addons, third-party plugins, scripts, and player-facing features. My mining system has 14 upgrade steps, and my Farmer system has 10 levels. I describe the four economy value types separately because I do not claim that they are interchangeable.

See [Architecture](ARCHITECTURE.md), [Custom Systems](CUSTOM_SYSTEMS.md), [Economy](ECONOMY_SYSTEM.md) for the details I include in this portfolio.

## Security and privacy

I keep credentials, access details, production settings, databases, player and world data, logs, and server backups out of the public repository. I do not publish private authentication or network settings.