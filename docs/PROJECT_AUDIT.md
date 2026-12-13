# Project audit

Here's what I can confirm about KavCraft. **Verified** means I've confirmed it or tested it. **Partially Verified** means I know part of the picture. **Unknown** means I don't have enough information to make a clear claim yet.

## Findings

| Area | Status | What I can confirm |
|---|---|---|
| Production hosting | Verified | KavCraft runs on my VDS. |
| Active server build | Verified | I run Purpur 26.2, build 2612. |
| Skyblock platform | Verified | I use BentoBox with BSkyBlock. |
| Custom development | Verified | I've built or customized features across many plugins. I mark which systems run on my VDS and which are still local pilots, and I credit third-party plugin bases. |
| Economy | Verified | Primary money, Öz, Maden Öz, and KavCoin are separate value systems, each with its own market or trade flow. I don't describe them as one balance or claim every value can be exchanged for another. |
| Rank hierarchy | Unknown | I haven't added the VIP group order yet; I'll update it after I check what can be shared. |
| Performance | Verified | I tested with 100 concurrent players and held 20 TPS on my VDS. |
| KavCraft Radio | Verified | I built KavCraft Radio's plugin and service, and run them on my VDS. |

## System overview

KavCraft uses BentoBox and BSkyBlock for islands, with my addons, third-party plugins, scripts, and custom gameplay systems around them. Mining has 14 skill steps; Farmer has 10 levels. The four value systems each have their own role and market or trade flow.

See [Architecture](ARCHITECTURE.md), [Custom Systems](CUSTOM_SYSTEMS.md), and [Economy](ECONOMY_SYSTEM.md) for more.

## Security and privacy

I leave credentials, panel details, server settings, databases, player and world data, logs, and backups out of this repo. I don't publish private login or network details.
