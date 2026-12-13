# KavCraft
### My Minecraft Skyblock server

![Platform](https://img.shields.io/badge/Platform-Minecraft%20Skyblock-5B8731) ![Portfolio](https://img.shields.io/badge/Portfolio-systems%20engineering-2C7A7B)

Hi! KavCraft is my Minecraft Skyblock server. I run it on a VDS, and this repo is where I show the systems I've built or customized: BentoBox addons, mining, minions, the economy, Dörtyol, and KavCraft Radio. Server files and private access details stay out of the repo.

## Server setup

KavCraft runs on Purpur 26.2 (build 2612). BentoBox and BSkyBlock handle the island game mode. My addons, scripts, third-party plugins, and services add the rest.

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

- Minecraft Java server on Purpur
- BentoBox and BSkyBlock
- Java-based BentoBox addons, Skript, and plugin integrations
- Custom gameplay and service systems

## Systems I've built or customized

- **BentoBox addons:** I made KavCraftIslandManager and KavCraftUpgrades to add island tools and upgrades.
- **Mining:** I built a 14-step skill path through staged mine areas.
- **Dörtyol:** Four islands sit around the main spawn, each with a different mob challenge. I used a third-party mob plugin as the base and added around 30 KavCraft mob variants with custom effects and hit behavior. [See the screenshots](docs/DORTYOL_GALLERY.md).
- **Farmer:** I set up a 10-level storage and sales progression.
- **Minions:** I customized an existing minion plugin with a 3×3 miner platform, a fisher's pool, and my own coal-fuel flow. [See the screenshots](docs/MINION_GALLERY.md).
- **Economy:** Spawners add Öz to their island's shared balance at different hourly rates. The island owner can spend it in the Öz Market. Öz, primary money, Maden Öz, and KavCoin are separate, each with its own market or trade flow.
- **Spawner and island features:** I connected spawner drops to Farmer storage; that item flow stays separate from Öz.
- **KavCraft Radio:** I built the plugin, infrastructure, and service, and run them on my VDS. The /radyo command opens a player-specific browser page in the background. It shows the linked player's in-game name and rank, while channel and volume controls stay in the game.

## Mining preview

![KavCraft mining area overview](assets/mining/01-maden-alani-genel.png)

[See the mine atlas, skill menus, and ore storage](docs/MINING_GALLERY.md).

## Minion preview

![KavCraft miner minion working with its custom 3×3 platform](assets/minions/01-minyon-madenci-3x3.png)

[See the miner, fisher, and fuel interface](docs/MINION_GALLERY.md).

## Dörtyol preview

![Overview of Dörtyol's central spawn and four surrounding islands](assets/dortyol/02-four-islands.jpg)

[See the mob encounters and island layout](docs/DORTYOL_GALLERY.md).

## KavCraft Radio preview

![KavCraft Radio browser player](assets/radio/01-kavcraft-radio-player.png)

[See the radio screenshots](docs/RADIO_GALLERY.md).

## Performance

I tested KavCraft on my VDS with 100 concurrent players while holding 20 TPS.

## Explore the project

- [Project audit](docs/PROJECT_AUDIT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Economy system](docs/ECONOMY_SYSTEM.md)
- [Öz economy screenshots](docs/OZ_ECONOMY_GALLERY.md)
- [Custom systems](docs/CUSTOM_SYSTEMS.md)
- [Project stories](docs/PROJECT_STORIES.md)
- [Minion screenshots](docs/MINION_GALLERY.md)
- [KavCraft Radio screenshots](docs/RADIO_GALLERY.md)
- [LinkedIn summary](docs/LINKEDIN.md)
- [System diagrams](diagrams/)
- [Security policy](SECURITY.md)

No reuse license is granted at this time. See [LICENSE](LICENSE).
