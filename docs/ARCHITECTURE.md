# Architecture

I run KavCraft production on a VDS. BentoBox and BSkyBlock form the island foundation; I build on top of them with my own addons, third-party plugins, and custom gameplay systems.

```mermaid
flowchart TB
  Player[Player] --> Runtime["KavCraft production · VDS"]
  Runtime --> Bento[BentoBox]
  Bento --> Sky[BSkyBlock]
  Bento --> ThirdAddons["Third-party addons"]
  Bento --> KavAddons["KavCraftIslandManager\nKavCraftUpgrades"]
  Runtime --> ThirdPlugins["Third-party plugins and services"]
  Runtime --> KavSystems["My custom systems"]
  KavSystems --> Radio["KavCraft Radio"]
  Radio --> Browser["Player-linked browser tab"]
```

## BentoBox addon design

I developed KavCraftIslandManager and KavCraftUpgrades as separate BentoBox addons. They extend the island layer rather than replacing BentoBox or BSkyBlock. I keep their source code outside this documentation-only portfolio.

## KavCraft Radio

I built KavCraft Radio as my own end-to-end system, including the plugin, infrastructure, and service layer. A player opens an in-game link to pair their account with a browser tab, then chooses a channel and controls playback from the game. I run the system on my VDS.

## Player interaction

```mermaid
sequenceDiagram
  actor Player
  participant UI as Menus and commands
  participant Systems as My plugin systems
  participant Skyblock as BentoBox / BSkyBlock
  Player->>UI: Use a configured feature
  UI->>Systems: Invoke the feature
  Systems->>Skyblock: Use island context where relevant
  Skyblock-->>Systems: Return island state or event
  Systems-->>Player: Show the result
```

The diagram shows the general layout; individual features use the parts they need.