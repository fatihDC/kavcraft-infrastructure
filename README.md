# KavCraft
### My Minecraft Skyblock systems and infrastructure project

![Platform](https://img.shields.io/badge/Platform-Minecraft%20Skyblock-5B8731) ![Portfolio](https://img.shields.io/badge/Portfolio-systems%20engineering-2C7A7B)

Hi! I build and run KavCraft, my Minecraft Skyblock project on a VDS. This repository is my portfolio for the systems I work on: BentoBox island features, custom addons, player progression, economy integrations, and the infrastructure that brings them together. I keep the public material focused on how the project is designed, without sharing private server files or access details.

## How I put the system together

I run the production server on a VDS. BentoBox and its BSkyBlock game mode provide the island foundation; third-party plugins and my own systems add gameplay, progression, menus, and services.

```mermaid
flowchart TB
  Player[Player] --> Runtime["KavCraft production · VDS"]
  Runtime --> Bento[BentoBox]
  Bento --> Sky[BSkyBlock]
  Bento --> ThirdAddons["Third-party addons"]
  Bento --> KavAddons["My BentoBox addons"]
  Runtime --> Plugins["Gameplay and service plugins"]
  Runtime --> Custom["My custom systems"]
  Custom --> Radio["KavCraft Radio"]
  Radio --> Browser["Player-linked browser tab"]
```

### Technologies

- Minecraft Java server, running on a VDS
- BentoBox and BSkyBlock
- Java-based BentoBox addons, Skript, and plugin integrations
- Custom player-facing progression and service systems

## Systems I built and configured

- **BentoBox addons:** I developed KavCraftIslandManager and KavCraftUpgrades as addons that extend the island platform.
- **Mining progression:** I built the system myself, with a 14-step mining-skill path across staged mine areas.
- **Dörtyol:** I built a four-route warp from the main spawn to forest, ice, volcano, and desert islands, each with a different mob challenge.
- **Farmer:** I configured a 10-level storage and sales progression.
- **Economy:** I built the island-scoped Öz system myself and keep it distinct from primary money, Maden Öz, and KavCoin.
- **Spawner and island features:** I connected spawner activity with island Öz and its market through the project configuration.
- **KavCraft Radio:** I built the system end to end, including its plugin, infrastructure, and service layer. Players pair their in-game account with a browser tab, choose a channel, and control playback in game. I run it on my VDS.

## Mining system preview

![KavCraft mining area overview](assets/mining/01-maden-alani-genel.png)

I designed mining as a progression across staged mine areas. [Browse the mining screenshots](docs/MINING_GALLERY.md) to see the atlas, skill interfaces, and ore storage.

## Performance

I tested KavCraft on my production VDS with **100 concurrent players while maintaining 20 TPS**.

## Explore the project

- [Project audit](docs/PROJECT_AUDIT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Economy system](docs/ECONOMY_SYSTEM.md)
- [Custom systems](docs/CUSTOM_SYSTEMS.md)
- [Project stories](docs/PROJECT_STORIES.md)
- [Performance](docs/PERFORMANCE.md)
- [LinkedIn summary](docs/LINKEDIN.md)
- [System diagrams](diagrams/)
- [Security policy](SECURITY.md)

I have not chosen a code license yet. See [LICENSE](LICENSE) for the current status.