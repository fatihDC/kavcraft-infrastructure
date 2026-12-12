# Custom Systems

## Source-available components

- **KavCraftIslandManager:** a BentoBox addon with source and configuration for island-management features.
- **KavCraftUpgrades:** a BentoBox addon with source for configurable island upgrade categories.
- **KavCraftServerMarket:** a categorized market component with source and an economy API integration.
- **Spawner display helper:** a small source-available utility associated with SmartSpawner.

These are separate from the third-party platforms they integrate with. The production server runs on a VDS; source availability in the separate backup varies by component.

## Configured progression systems

### Mining

The mining interface contains 14 personalized upgrade entries and references progression requirements and multiple costs. Individual formulas and upgrade names are omitted from this high-level portfolio.

### Farmer

Farmer configuration defines a 10-level storage and sales progression. Exact capacities, prices, tax rates, and product details are omitted.

### Spawners and island features

SmartSpawner and related menus connect spawner activity to an island-scoped Öz balance and market. The server has been load-tested on its VDS; that test does not imply every individual feature was included in the same test.

## KavCraft Radio

KavCraft Radio is a fully custom, KavCraft-owned system, including its plugin, infrastructure, and service layer. A player links the in-game session to a browser tab, then selects channels and controls playback in game. The owner confirms the current implementation runs on the VDS. Its source and operational details are private and are not part of this portfolio.

## Other components

The project also contains custom-named components associated with fishing, mining, markets, minions, storage, and plugin bridges. Several have limited source in the documentation backup. Their names alone are not treated as proof of implementation, and binary-only systems are not represented as source code.

Skript files in the backup describe login, utility-menu, and teleport behaviors. They are separate from the owner-confirmed VDS radio system.