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
  Player --> InGame["Minecraft /radyo and in-game controls"]
  Custom --> Radio["KavCraft Radio"]
  InGame -->|/radyo| Radio
  Radio -->|Player-specific link| Browser["Background browser player"]
  Browser --> Identity["Shows linked player name and rank"]
  Browser --> Audio["Selected channel audio"]
  InGame -->|Channel, playback and volume| Radio
```

### Technologies

- Minecraft Java server, running on a VDS
- BentoBox and BSkyBlock
- Java-based BentoBox addons, Skript, and plugin integrations
- Custom player-facing progression and service systems

## Systems I built and configured

- **BentoBox addons:** I developed KavCraftIslandManager and KavCraftUpgrades as addons that extend the island platform.
- **Mining progression:** I built the system myself, with a 14-step mining-skill path across staged mine areas.
- **Dörtyol:** I shaped a four-island combat route around the main spawn. On top of an existing third-party mob plugin, I added around 30 KavCraft-specific mob variants with custom effects and hit behaviors across different difficulty levels. [See the screenshots](docs/DORTYOL_GALLERY.md).
- **Farmer:** I configured a 10-level storage and sales progression.
- **Minion roles:** I extended an existing minion platform with a miner that creates a 3×3 automatic excavation platform and a fisher with a dedicated fishing pool. I also built a custom coal-fuel flow. [See the screenshots](docs/MINION_GALLERY.md).
- **Economy:** I built Öz as a shared island balance. Spawner-specific hourly production is credited directly to the island, and the island owner can spend it in the Öz Market. I keep Öz separate from primary money, Maden Öz, and KavCoin.
- **Spawner and island features:** I connected spawner output with Farmer storage while keeping item production separate from the Öz balance.
- **KavCraft Radio:** I built the plugin, infrastructure, and service layer end to end. I designed `/radyo` to generate a player-specific link that opens a browser audio player in the background and displays the linked player’s in-game name and rank. Players change channels, control playback, and adjust volume in game without switching tabs. I run it on my VDS.

## Mining system preview

![KavCraft mining area overview](assets/mining/01-maden-alani-genel.png)

I designed mining as a progression across staged mine areas. [Browse the mining screenshots](docs/MINING_GALLERY.md) to see the atlas, skill interfaces, and ore storage.

## Minion system preview

![KavCraft miner minion working with its custom 3×3 platform](assets/minions/01-minyon-madenci-3x3.png)

[See the miner, fisher, and fuel screenshots](docs/MINION_GALLERY.md).

## Dörtyol preview

![Overview of Dörtyol's central spawn and four surrounding islands](assets/dortyol/02-four-islands.jpg)

[See the mob encounters and area overview](docs/DORTYOL_GALLERY.md).

## KavCraft Radio preview

![KavCraft Radio browser player](assets/radio/01-kavcraft-radio-player.png)

[See the radio screenshots and player flow](docs/RADIO_GALLERY.md).

## Performance

I tested KavCraft on my production VDS with **100 concurrent players while maintaining 20 TPS**.

## Explore the project

- [Project audit](docs/PROJECT_AUDIT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Economy system](docs/ECONOMY_SYSTEM.md)
- [Öz economy screenshots](docs/OZ_ECONOMY_GALLERY.md)
- [Custom systems](docs/CUSTOM_SYSTEMS.md)
- [Project stories](docs/PROJECT_STORIES.md)
- [Performance](docs/PERFORMANCE.md)
- [Minion screenshots](docs/MINION_GALLERY.md)
- [KavCraft Radio screenshots](docs/RADIO_GALLERY.md)
- [LinkedIn summary](docs/LINKEDIN.md)
- [System diagrams](diagrams/)
- [Security policy](SECURITY.md)

I have not chosen a code license yet. See [LICENSE](LICENSE) for the current status.