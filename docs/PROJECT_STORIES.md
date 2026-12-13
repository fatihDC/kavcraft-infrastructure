# Selected Project Stories

I built KavCraft by extending established plugins where it made sense and creating custom systems around the server's needs. These stories focus on my work and keep the public description at a high level.

**Status guide:** VDS-confirmed means I have confirmed the feature on the production VDS. Source-backed means Java source is present in my local project. Local pilot means I developed the feature in the local project; I do not use that label to imply it is running on the VDS.

## Island management

I developed two BentoBox addons: KavCraftIslandManager and KavCraftUpgrades. The first brings island information, member actions, welcome messages, visual preferences, and safety and utility features into a cohesive player experience. The second adds an island upgrade and progression layer. I designed both to build on BentoBox's island identity and permission model instead of creating parallel systems. That made integration a central part of the work: each feature had to respect the island and its existing protection rules.

**Status:** Java source is present in my local project.

## Öz — my island economy

I designed and built the Öz system myself, end to end. Each spawner type credits its own hourly Öz output directly to the shared island balance, and the island owner can spend that balance in the Öz Market. I tied the flow to island identity so production and spending stay with the right island. I tested the hourly payout, ownership, and spending flow extensively and found no issues in the tested paths. I keep Öz separate from primary money, Maden Öz, and KavCoin, each of which has its own market or trade flow. The gallery shows one example spawner rate; I keep the full rate table, prices, and internal calculations private.

**Status:** Custom system developed by me; detailed implementation stays private.

**Screenshots:** [Open the Öz economy gallery](OZ_ECONOMY_GALLERY.md).

## Mining progression

I designed and built KavCraft's mining system myself. Its core is a 14-step mining-skill progression across staged mine areas. I worked through how access and skill growth fit together so each stage gives players a clear next goal. I also developed supporting components for mine resets, quests, and rewards, expanding the progression beyond the skill path. The public version keeps upgrade names and balance details at a high level.

**Status:** I built the mining-skill progression and staged areas. My local project notes also track additional reset and quest pilots.

**Screenshots:** [Open the mining gallery](MINING_GALLERY.md).

## Fishing progression

I wanted fishing to feel like its own progression system, so I developed a local pilot with more than a single catch action. The source covers a fishing minigame, player progression, rod upgrades and perks, catch and reward handling, records, and competition features. I split the work into focused components so I could refine the gameplay loop and its rewards independently. This project shows the kind of player-facing system I like building: a familiar activity with a deeper reason to keep playing.

**Status:** Local pilot; Java source for this progression system is present in my local project.

## Minion integrations

I extended an existing minion platform with two role-specific gameplay loops. My miner minion creates a 3×3 automatic excavation platform, while my fisher minion works with a dedicated integrated fishing pool. I also built a custom fuel flow: players can add coal, see the remaining runtime, and reclaim unused fuel; when storage is full, the minion keeps its remaining work time instead of consuming fuel. I connected these behaviors with the wider island item and progression flow. My contribution is the custom logic and integration around the existing platform, not authorship of its base plugin.

**Status:** VDS-confirmed; I run the custom miner and fisher roles and their fuel flow on KavCraft.

**Screenshots:** [Open the minion gallery](MINION_GALLERY.md).

## Markets and currency features

I developed a categorized Java market for KavCraft and connected it to the server's economy provider. I also worked on separate market and KavCoin components in the local project. I kept these features distinct from the Öz ledger so each system has a clear role in the wider economy. I describe the components for which I have source separately from customized plugin builds whose underlying source is not part of this portfolio.

**Status:** The market has source in my local project; related components include local pilot work.

## SmartSpawner and Farmer integration

I configured Farmer as a 10-level storage and sales progression, then worked on connecting spawner output with Farmer storage so the two systems could support the same island gameplay loop. A key part of the integration was deciding how items should behave when storage could not accept more, rather than letting output disappear silently. I also kept this item flow distinct from Öz: one concerns produced goods, the other is an island currency. I describe my work here as integration between customized plugin builds, without claiming source code I do not have.

**Status:** The integration is documented in the local project notes.

## KavCraft Radio

I built KavCraft Radio end to end: its plugin, infrastructure, and service layer. I designed `/radyo` to generate a player-specific link that opens the browser player in the background. The page shows the linked player’s in-game name and rank and plays the selected station; players can change channels, start or stop playback, and adjust volume from inside the game without switching tabs. I run the service on my VDS and keep the private link format and implementation out of this portfolio.

**Status:** VDS-confirmed; implementation code stays private.

**Screenshots:** [Open the radio gallery](RADIO_GALLERY.md).

## Dörtyol — four-island combat route

I shaped Dörtyol as a combat route around the main spawn, connecting it with four surrounding islands where the challenge changes from route to route. The mob system is built on a third-party plugin; my work is the KavCraft-specific layer on top of it. I added around 30 mob variants and customized their effects and hit behavior to give encounters their own character. That let me create more variety in the routes while building on an existing mob framework, rather than presenting the underlying plugin as my own.

**Status:** VDS-confirmed; the mob framework is third-party, and my contribution is its KavCraft-specific content and customization.

**Screenshots:** [Open the Dörtyol gallery](DORTYOL_GALLERY.md).
