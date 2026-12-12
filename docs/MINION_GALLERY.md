# Custom Minion Roles

I extended an existing minion platform with gameplay behavior designed for KavCraft. The base plugin is not my work; my contribution is the custom role logic, work areas, and fuel flow built around it.

## Miner minion

My miner minion creates a 3×3 automatic excavation platform for its work.

![KavCraft miner minion and its 3×3 excavation platform](../assets/minions/01-minyon-madenci-3x3.png)

## Fisher minion

My fisher minion uses a dedicated fishing pool integrated with its work area.

![KavCraft fisher minion with its integrated fishing pool](../assets/minions/02-minyon-balikci-havuz.png)

## Fuel interface

I built the fuel flow around coal. The interface shows fuel load and estimated runtime, allows unused fuel to be reclaimed, and preserves remaining work time when storage is full.

![Minion coal fuel interface showing runtime and fuel handling](../assets/minions/03-minyon-yakit-arayuzu.png)

**Status:** I run these custom minion roles and the fuel flow on KavCraft VDS. The images show the player-facing behavior; account details have been cropped out.