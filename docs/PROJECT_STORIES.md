# Selected Project Stories

I built KavCraft by extending established plugins where it made sense and creating custom systems around the server's needs. These stories focus on my work and keep the public description at a high level.

**Status guide:** VDS-confirmed means I have confirmed the feature on the production VDS. Source-backed means Java source is present in my local project. Local pilot means I developed the feature in the local project; I do not use that label to imply it is running on the VDS.

## Island management

I developed KavCraftIslandManager as a BentoBox addon to bring common island tasks into a more cohesive player experience. The addon brings together island information, member actions, welcome messages, visual preferences, and safety and utility features. I designed it to build on BentoBox's island identity and permission model instead of creating a parallel system. That made integration a central part of the work: each player-facing feature had to respect the island and its existing protection rules.

**Status:** Java source is present in my local project.

## Öz — my island economy

I designed and built the Öz system myself, end to end. I spent a lot of time making its parts work together as a real island economy: spawner activity contributes to an island-scoped balance, and players use Öz through a dedicated market. I tied the system to island identity so activity and value stay associated with the right island, and I worked on ways for players to understand their balance and production. I keep Öz separate from primary money, Maden Öz, and KavCoin. I leave exact rates, prices, and internal calculations out of this portfolio.

**Status:** Custom system developed by me; detailed implementation stays private.

## Mining progression

I designed the mining progression around 14 upgrade steps. I also developed a broader local mining pilot covering mine access, reset behavior, quests, and reward systems. I treated progression, the mine experience, and its supporting menus as connected parts of one player journey rather than isolated features. The 14-step upgrade system is the concise portfolio view; the reset and quest work is a separate development track.

**Status:** The 14-step progression is documented in the project. The extended reset and quest work is marked as a local pilot.

## Fishing progression

I wanted fishing to feel like its own progression system, so I developed a local pilot with more than a single catch action. The source covers a fishing minigame, player progression, rod upgrades and perks, catch and reward handling, records, and competition features. I split the work into focused components so I could refine the gameplay loop and its rewards independently. This project shows the kind of player-facing system I like building: a familiar activity with a deeper reason to keep playing.

**Status:** Local pilot with source in my project materials.

## Minion integrations

I built custom bridges around the existing minion platform for miner and fisher roles. My work covers custom fuel and progression flows, player menus, and routing the resulting items into island storage and related systems. I paid particular attention to integration behavior so the custom bridges could work alongside the existing minion lifecycle. This is a good example of my work extending a third-party platform instead of replacing it.

**Status:** Local pilot with source in my project materials.

## Markets and currency features

I developed a categorized Java market for KavCraft and connected it to the server's economy provider. I also worked on separate market and KavCoin components in the local project. I kept these features distinct from the Öz ledger so each system has a clear role in the wider economy. I describe the components for which I have source separately from customized plugin builds whose underlying source is not part of this portfolio.

**Status:** The market has source in my local project; related components include local pilot work.

## SmartSpawner and Farmer integration

I worked on connecting spawner output with Farmer storage so the two systems could support the same island gameplay loop. A key part of the integration was deciding how items should behave when storage could not accept more, rather than letting output disappear silently. I also kept this item flow distinct from Öz: one concerns produced goods, the other is an island currency. I describe my work here as integration between customized plugin builds, without claiming source code I do not have.

**Status:** The integration is documented in the local project notes.

## KavCraft Radio

I built KavCraft Radio as my own end-to-end system, including the plugin, infrastructure, and service layer. A player opens a link in game to pair their account with a browser tab, then chooses or changes a channel and controls playback from the game. I run the system on my VDS. I designed the player flow and the service behind it as one KavCraft system, while keeping its private implementation and operational details out of this repository.

**Status:** VDS-confirmed; implementation code stays private.