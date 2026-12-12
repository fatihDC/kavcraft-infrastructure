# KavCraft
### Infrastructure, Systems Architecture & Engineering

**A Custom-Engineered Skyblock Network**

![Platform](https://img.shields.io/badge/Platform-Minecraft%20Skyblock-5B8731) ![Portfolio](https://img.shields.io/badge/Portfolio-systems%20engineering-2C7A7B)

Hi, welcome to my KavCraft portfolio. This is where I share the systems work behind a Minecraft Skyblock project: how its island platform fits together, where custom features sit alongside third-party plugins, and what I learned connecting progression, economy, and server operations.

This repository is a documentation-only overview. It does not include production settings, plugin binaries or source, player/world data, logs, or screenshots.

## What the project includes

KavCraft is built around BentoBox and BSkyBlock, with additional plugins, scripts, and KavCraft-specific addons. The project contains Purpur and Paper artifacts, so the active production build is still unconfirmed. Hosting details, Java runtime, and deployment process are not established in the reviewed materials.

```mermaid
flowchart TB
  Player[Player] --> Runtime["Minecraft server environment"]
  Runtime --> Bento[BentoBox]
  Bento --> Sky[BSkyBlock]
  Bento --> Addons["Third-party and KavCraft addons"]
  Runtime --> Plugins["Gameplay · menus · permissions · economy APIs"]
  Runtime --> Custom["KavCraft systems\nsource availability varies"]
```

For a closer look, start with [Architecture](docs/ARCHITECTURE.md) or browse the [editable diagrams](diagrams/).

## Systems I worked on

- **Island features:** Java source is available for the KavCraftIslandManager and KavCraftUpgrades BentoBox addons.
- **Mining progression:** the player interface presents 14 personal upgrade entries.
- **Automated Farmer:** configuration defines a 10-level storage and sales progression.
- **Spawner and island economy:** project configuration connects active spawner activity with a separate island Öz balance and market.
- **KavCraft Radio:** a fully custom, KavCraft-owned radio system. Players connect their game session to a browser tab, choose a channel, and control playback in game. Its private implementation currently runs on the VDS and is not included here.
- **Additional integrations:** mining, fishing, markets, minions, and utility features appear in the project, with varying levels of source availability.

I’ve kept the descriptions at a high level where implementation details or live behavior could not be verified. The [custom systems guide](docs/CUSTOM_SYSTEMS.md) explains those boundaries.

## Economy and performance

The reviewed files refer to four separate value types: primary money, island Öz, Maden Öz, and KavCoin. Their full relationships are not known, so I describe them separately in the [economy overview](docs/ECONOMY_SYSTEM.md).

The project also includes performance-related configuration and profiling tools. I have not used measured results here, so there are no TPS/MSPT or player-capacity claims. See [Performance](docs/PERFORMANCE.md).

## Explore the portfolio

- [Project audit](docs/PROJECT_AUDIT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Economy system](docs/ECONOMY_SYSTEM.md)
- [Custom systems](docs/CUSTOM_SYSTEMS.md)
- [Performance](docs/PERFORMANCE.md)
- [LinkedIn summary](docs/LINKEDIN.md)
- [Mermaid diagrams](diagrams/)
- [Security notes](SECURITY.md)

The license is still undecided; see [LICENSE](LICENSE) for the current status.
