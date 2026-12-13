# Architecture

I run KavCraft production on Purpur 26.2 (build 2612) on a VDS. BentoBox and BSkyBlock form the island foundation; I build on top of them with my own addons, third-party plugins, and custom gameplay systems.

```mermaid
flowchart TB
  Player[Player] --> Runtime["KavCraft production · VDS"]
  Runtime --> Bento[BentoBox]
  Bento --> Sky[BSkyBlock]
  Bento --> ThirdAddons["Third-party addons"]
  Bento --> KavAddons["KavCraftIslandManager\nKavCraftUpgrades"]
  Runtime --> ThirdPlugins["Third-party plugins and services"]
  Runtime --> KavSystems["My custom systems"]
  Player --> InGame["Minecraft /radyo and in-game controls"]
  KavSystems --> Radio["KavCraft Radio"]
  InGame -->|/radyo| Radio
  Radio -->|Player-specific link| Browser["Background browser player"]
  Browser --> Identity["Shows linked player name and rank"]
  Browser --> Audio["Selected channel audio"]
  InGame -->|Channel, playback and volume| Radio
```

## BentoBox addon design

I developed KavCraftIslandManager and KavCraftUpgrades as separate BentoBox addons. They extend the island layer rather than replacing BentoBox or BSkyBlock. I keep their source code outside this documentation-only portfolio.

## KavCraft Radio

I built KavCraft Radio end to end: its plugin, infrastructure, and service layer. I designed `/radyo` to generate a player-specific link that opens the browser player in the background. The page shows the linked player’s in-game name and rank and plays the selected station; players can change channels, start or stop playback, and adjust volume from inside the game without switching tabs. I run the service on my VDS and keep the private link format and implementation out of this portfolio.

```mermaid
sequenceDiagram
  actor Player
  participant Game as In-game /radyo menu
  participant Radio as KavCraft Radio
  participant Browser as Background browser player
  Player->>Game: Run /radyo
  Game->>Radio: Request a player-specific link
  Radio-->>Game: Return the link
  Game-->>Browser: Open the player page in the background
  Browser->>Radio: Load the linked player session
  Radio-->>Browser: Show player name and rank; play audio
  Player->>Game: Select channel, playback, or volume
  Game->>Radio: Apply in-game controls
  Radio-->>Browser: Update selected audio
```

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