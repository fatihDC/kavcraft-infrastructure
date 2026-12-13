# Architecture

KavCraft runs on Purpur 26.2 (build 2612) on my VDS. BentoBox and BSkyBlock handle islands. My addons, other plugins, and scripts add the rest of the gameplay.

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

## BentoBox addons

I built KavCraftIslandManager and KavCraftUpgrades as separate BentoBox addons. They add island features and upgrades while using BentoBox's island and permission handling.

## KavCraft Radio

I built the plugin, infrastructure, and service behind KavCraft Radio, and run them on my VDS. Players use /radyo to get a personal link that opens the page in a background browser tab. It shows their in-game name and rank; they choose the station and control playback and volume from the game.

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

## Other interactions

Menus and commands pass actions to my plugins. When a feature needs island information, it uses BentoBox and BSkyBlock.

```mermaid
sequenceDiagram
  actor Player
  participant UI as Menus and commands
  participant Systems as My plugin systems
  participant Skyblock as BentoBox / BSkyBlock
  Player->>UI: Use a configured feature
  UI->>Systems: Invoke the feature
  Systems->>Skyblock: Use island context where needed
  Skyblock-->>Systems: Return island state or event
  Systems-->>Player: Show the result
```
