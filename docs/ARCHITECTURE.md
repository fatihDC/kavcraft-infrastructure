# Architecture

## Overview

KavCraft's production server runs on a VDS. The separate documentation/backup copy contains multiple server artifacts, so it does not establish the exact engine build currently deployed. The public portfolio intentionally omits hosting access, network, authentication, and deployment implementation details.

```mermaid
flowchart TB
  Player[Player] --> Runtime["KavCraft production server · VDS"]
  Runtime --> Bento[BentoBox]
  Bento --> Sky[BSkyBlock]
  Bento --> ThirdAddons["Third-party addons"]
  Bento --> KavAddons["KavCraftIslandManager\nKavCraftUpgrades"]
  Runtime --> ThirdPlugins["Third-party gameplay and service plugins"]
  Runtime --> KavTools["KavCraft systems\nsource availability varies"]
  Runtime --> Radio["KavCraft Radio · custom"]
```

## BentoBox addon design

KavCraftIslandManager and KavCraftUpgrades have Java source and addon descriptors in the reviewed backup. They are separate addons layered on BentoBox. Other components have mixed source availability; see [Custom Systems](CUSTOM_SYSTEMS.md).

## KavCraft Radio

The owner confirms that KavCraft Radio is a fully custom system running on the VDS. Players link the in-game session with a browser tab, select a channel, and control playback from the game. The private implementation is not included in this portfolio.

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
  Note over Systems,Skyblock: Conceptual system view; plugin-level interactions vary
```