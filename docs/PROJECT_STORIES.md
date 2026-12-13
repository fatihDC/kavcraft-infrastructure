# Project stories

KavCraft is where I build and customize the Skyblock features I want to play with. I use existing plugins when they fit and add my own addons or systems around them. I note what runs on the VDS and what is still a local pilot.

**Status notes:** **VDS-confirmed** means the feature runs on my server. **Source-backed** means I have the Java source in my project. **Local pilot** means I built it locally but haven't confirmed it on the VDS.

## Island management

I built two BentoBox addons: KavCraftIslandManager and KavCraftUpgrades. One adds island info, member actions, welcome messages, visual options, and utility features. The other adds island upgrades. Both use BentoBox's island and permission handling rather than keeping a separate copy of island data.

**Status:** Java source is in my project.

## Öz — my island economy

I built Öz myself. Each spawner type adds its own hourly amount to the shared island balance, and the island owner can spend it in the Öz Market. I tied payouts and purchases to the island, so the balance stays with the right island. I've tested that flow extensively and haven't found bugs in the paths I've tested.

Öz is separate from primary money, Maden Öz, and KavCoin. Each has its own market or trade flow. The screenshots show one spawner's hourly rate; the full rate table, prices, and balancing details stay private.

**Status:** My own system; full implementation details aren't public.

**Screenshots:** [Open the Öz economy gallery](OZ_ECONOMY_GALLERY.md).

## Mining progression

I built a 14-step mining-skill path through staged mine areas. I designed the access and upgrade flow so players always have a next goal. I also worked on mine resets, quests, and rewards; some of that work is still in local pilots. The public screenshots don't show exact skill costs.

**Status:** I built the skill path and staged areas. Reset and quest work is still tracked in my local project.

**Screenshots:** [Open the mining gallery](MINING_GALLERY.md).

## Fishing progression

I started this as a local pilot to give fishing more to do than just wait for a catch. It includes a minigame, player progression, rod upgrades and perks, catch and reward handling, records, and competition features. I split the work into separate parts so I could tune the minigame and rewards more easily.

**Status:** Local pilot; Java source is in my project.

## Minion integrations

I customized a third-party minion plugin for two KavCraft roles. The miner works on a 3×3 excavation platform; the fisher uses its own pool. I added a coal-fuel menu that shows the remaining runtime, lets players reclaim unused fuel, and stops consuming fuel while storage is full.

These roles and the fuel flow run on my VDS. The base minion plugin is third-party; my work is the custom behavior around it.

**Screenshots:** [Open the minion gallery](MINION_GALLERY.md).

## Markets and currencies

I built a Java market with categories and connected it to the server's economy provider. I also have separate market and KavCoin components in my local project. Some custom plugin JARs don't have source available, so I describe my changes to them separately from the Java systems I built.

**Status:** The Java market has source in my project; related components include local pilot work.

## Farmer and SmartSpawner

I set up Farmer as a 10-level storage and sales progression. I also worked on sending spawner output to Farmer storage and handling full storage so items don't disappear without a trace. This is an item flow, separate from Öz, which is a currency.

**Status:** I have this integration in my project notes.

## KavCraft Radio

I built KavCraft Radio's plugin, infrastructure, and service, and run it on my VDS. Players use /radyo to get a personal link that opens the radio page in the background. The page shows the player's in-game name and rank; channel and volume controls stay in the game.

**Screenshots:** [Open the radio gallery](RADIO_GALLERY.md).

## Dörtyol — four-island combat route

Dörtyol connects the main spawn with four islands and mobs at different difficulty levels. I use a third-party plugin for the mob framework, then add around 30 KavCraft-specific mob variants with custom effects and hit behavior. The base plugin isn't mine; the mob setups and effects are my additions.

**Status:** VDS-confirmed.

**Screenshots:** [Open the Dörtyol gallery](DORTYOL_GALLERY.md).
