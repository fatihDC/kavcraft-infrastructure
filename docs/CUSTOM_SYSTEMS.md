# Custom Systems

## Source-available components

- **KavCraftIslandManager:** a BentoBox addon with source and configuration for island-management features.
- **KavCraftUpgrades:** a BentoBox addon with source for configurable island upgrade categories.
- **KavCraftServerMarket:** a categorized market component with source and an economy API integration.
- **Spawner display helper:** a small source-available utility associated with SmartSpawner.

These are separate from the third-party platforms they integrate with. Their presence in source does not imply production deployment or successful live operation.

## Configured progression systems

### Mining

The mining interface contains 14 personalized upgrade entries and references progression requirements and multiple costs. The complete mechanics and dependencies are not established by the public-safe material, so individual formulas and upgrade names are omitted.

### Farmer

Farmer configuration defines a 10-level storage and sales progression. Exact capacities, prices, tax rates, transfer behavior, and product integrations are omitted from this high-level portfolio.

### Spawners and island features

SmartSpawner configuration and related menus connect spawner activity to an island-scoped Öz balance and market. Full implementation and live behavior have not been independently tested.

## KavCraft Radio

KavCraft Radio is an end-to-end, KavCraft-owned system, including its plugin, infrastructure, and service layer. A player links the in-game session to a browser tab, then selects channels and controls playback in game. The current implementation runs on the VDS; its source and operational details are private and are not part of this portfolio. This description is based on the owner's account; the VDS implementation was not independently inspected or tested.
## Other components

The source project also contains custom-named components associated with fishing, mining, markets, minions, storage, and plugin bridges. Several are binary-only or have incomplete source in the reviewed folders. Their names alone are not treated as proof of implementation, and they are not claimed as source-authored software.

Skript files describe login, utility-menu, and teleport behaviors. File inspection does not establish that every script is enabled or functioning in a live environment.
