# Architecture

## Overview

KavCraft is a customized Minecraft Skyblock environment using the Purpur/Paper ecosystem, BentoBox, and BSkyBlock. Reviewed files include more than one server artifact, so the active production build is unknown. The public portfolio intentionally avoids hosting, network, authentication, and deployment specifics.

```mermaid
flowchart TB
  Player[Player] --> Runtime["Minecraft server environment"]
  Runtime --> Bento[BentoBox]
  Bento --> Sky[BSkyBlock]
  Bento --> ThirdAddons["Third-party addons"]
  Bento --> KavAddons["KavCraftIslandManager\nKavCraftUpgrades"]
  Runtime --> ThirdPlugins["Third-party gameplay and service plugins"]
  Runtime --> KavTools["KavCraft systems\nsource availability varies"]
```

## BentoBox addon design

KavCraftIslandManager and KavCraftUpgrades have Java source and addon descriptors in the reviewed project. They are separate addons layered on BentoBox. Other components have mixed source availability; see [Custom Systems](CUSTOM_SYSTEMS.md). Source/configuration evidence does not establish live compatibility.

## KavCraft Radio

The owner describes KavCraft Radio as a fully custom system: the player links the in-game session with a browser tab, selects a radio channel, and controls playback from the game. Its plugin and supporting service run privately on the VDS. Implementation details are intentionally omitted; this was not independently verified against the VDS.

```mermaid
flowchart LR
  Player[Player] --> Game["Minecraft game session"]
  Game --> Custom["KavCraft Radio plugin and service"]
  Custom --> Browser["Player-linked browser tab"]
  Player -->|channel and playback controls| Game
```
## Player interaction

```mermaid
sequenceDiagram
  actor Player
  participant UI as Menus and commands
  participant Systems as Plugin systems
  participant Skyblock as BentoBox / BSkyBlock
  Player->>UI: Use a configured feature
  UI->>Systems: Invoke a configured action
  Systems->>Skyblock: Use island context where integrated
  Skyblock-->>Systems: Island state or event
  Systems-->>Player: Feature response
  Note over Systems,Skyblock: Conceptual summary; not a live integration test
```
