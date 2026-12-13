# KavCraft — My Infrastructure and Systems Project

I build and run KavCraft, my Minecraft Skyblock project on a VDS. I work on the infrastructure and player-facing systems that bring the server together, including BentoBox and BSkyBlock addons, my 14-step mining-skill progression across staged mine areas, a 10-level Farmer system, and my own island-scoped Öz economy.

I built my Öz system as a shared island economy: each spawner type credits the island with its own hourly output, and the island owner can spend that balance in the Öz Market.

At the main spawn, I shaped Dörtyol into a four-island combat route with challenges at different difficulty levels. Using a third-party mob plugin as the foundation, I added around 30 KavCraft-specific mob variants and customized their effects and hit behavior. I built KavCraft Radio end to end too, including its plugin, infrastructure, and service layer. I designed `/radyo` to generate a player-specific link that opens the browser player in the background and displays the linked player’s in-game name and rank. Players change channels, start or stop playback, and adjust volume in game without switching tabs.

I also extended an existing minion platform with two custom role loops: a miner that creates a 3×3 excavation area and a fisher that works from a dedicated pool. I built a fuel interface for their work cycle as well.

I tested KavCraft on my VDS with 100 concurrent players while maintaining 20 TPS. Building the project has given me hands-on experience with Java addon development, plugin integration, scripting, system design, server operations, and technical documentation.

**Skills:** Java plugin development, Minecraft server administration, BentoBox addon development, scripting, API integration, progression and economy design, infrastructure operations, and technical writing.