## Lavendre v0.6.0-alpha

Lavendre is getting close to its full release.

### <font color="#FF4D4D">WARNING — Game-Breaking Update</font>

A fresh install and a new world are highly recommended. This update overhauls Overworld generation and removes mods with world content, including [Let's Do] Vinery. Existing worlds may lose blocks or items, show abrupt changes where old and new terrain meet, or fail to load. Back up your world and only test the upgrade on a copy.

<div align="center">
<img src="https://cdn.modrinth.com/data/cached_images/44f3fd23eaabfcf7f4d7079a245952c5216d55db.png" alt="">
</div>

## Highlights

### Fabric Upgrade and Performance

- **Fabric versions**
  - **Fabric Loader** upgrades from **0.19.5 to 0.20.1** on Minecraft **1.21.1**.
  - **Fabric API** updates from **0.116.17 to 0.116.18**.
  - **Fabric Language Kotlin** updates from **1.13.13 to 1.14.2**.
- **Chunk generation**
  - Added **C2ME** to spread chunk generation and loading work across CPU threads.
  - Added **Fast Noise** to optimize terrain generation.
- **Server performance**
  - Added **ServerCore** to tune chunk ticking on the server.
  - Added **Very Many Players** to optimize entity tracking.
  - Added **TT20** to help actions like mining and item pickup stay responsive when server ticks fall behind.
- **Rendering**
  - Updated **Entity Culling** to reduce unnecessary entity rendering.
  - Updated **More Culling** to reduce unnecessary rendering.
  - Updated **Optimized Block Entities** to reduce the cost of rendering block entities.
- **Stability and memory**
  - Added **Stuttering Screen Protection** to protect players from damage during severe frame drops.
  - Enabled experimental game logic optimizations in **Lithium**.
  - Switched **FerriteCore** to its smaller threading detector.
  - Disabled **spark's** background profiler to address crashes on macOS and Linux.

### QuestLog Rework

- **Chapters and discoveries**
  - Explore **1,053 quests across 12 chapters**, including the Adventurer's Handbook, Tutorials, farming, baking, fishing, photography, and decorating.
  - Some discoveries appear only after you encounter the relevant item or event.
- **Lunar events**
  - **Lullaby of the New Moon** follows seven lunar events.
  - The first sighting records each lunar discovery.
  - Later sightings unlock **Echoes** quests.
  - A **Blue Moon** grants more XP.
  - A Blue Moon also lowers anvil and enchanting costs.
  - An **Eternal Moon** boosts crop yields.
  - A **Frost Moon** brings fewer monster spawns.
- **Quest progression**
  - Added quests for **Kaleidoscope Cookery**.
  - Fixed cooking and crafting objectives that could stall progression.
- **QuestLog interface and guide**
  - Refreshed QuestLog's highlight colors.
  - Added a quest badge to the QuestLog inventory button.
  - Included a **Quest Guide** for customizing quests and chapters.

### A New Overworld

#### Terrain and Structures

- **Overworld generation**
  - **Tectonic**, **Blooming Biosphere**, and **CliffTree** replace the previous terrain setup from Continents and William Wythers' Overhauled Overworld.
  - Tectonic configures a taller, deeper Overworld with vertical limits of **Y −96 and Y 688**.
  - Tectonic's terrain settings include rolling hills.
  - Underground rivers are enabled.
  - Island generation is enabled.
  - Cave generation has been retuned.
  - **Biomes O' Plenty** no longer generates Auroral Garden, Dryland, Gravel Beach, Muskeg, Old Growth Dead Forest, Old Growth Woodland, Rainforest, Scrubland, Volcanic Plains, or Woodland.
- **Ancient Remnants**
  - Added **Ancient Remnants** ruins, including the Iridescent Monolith and Moonbloom Monument.
  - Tuned which biomes the monoliths and monuments can generate in.
  - **Lunar Scraps** and the **Lunar Codex** connect the ruins to Lavendre's moon lore.
- **Structure placement**
  - **Sparse Structures** spreads structures farther apart.
  - **Structurify** checks for flatter ground when placing structures.
  - **Structurify** also helps prevent structures from overlapping.

#### Movement and Spawning

- **Foliage**
  - **Tree leaves are solid again.** Modulation's passable foliage setting is disabled.
  - Scaffolding-style climbing through leaves is disabled.
  - Saplings and leaves keep their usual drops when the flower loot rules would otherwise affect them.
- **Spawn and chunk safety**
  - Safe spawn rules block surfaces such as leaves, powder snow, water, and lava.
  - ServerCore prevents players from moving into chunks that haven't loaded.
- **Day and night**
  - Days now last **25 minutes**.
  - Nights now last **15 minutes**.

#### Travel

- Added **Small Ships** for sailing.
- **Stagecoach travel**
  - Added **Feelix's Stagecoach** stops to discover around the world.
  - Stagecoach travel is available between discovered stops in the same dimension.
  - Stagecoach fares cost emeralds by default and scale with distance.
  - The stagecoach map can show other stops.
  - A placement preview shows where a stagecoach stop will go.
  - The stagecoach recipe uses a compass and an Echo Shard in place of a chest and gold block.

### Cooking and Farming

#### Cooking and Baking

- **Cooking mods**
  - Added **Kaleidoscope Cookery**.
  - Added **Kaleidoscope Tavern**.
  - Added **Hands-On Delight**.
  - Removed **[Let's Do] Vinery**.
  - Removed Vinery's Mizuno resource pack.
- **Cutting boards**
  - Cut raw or cooked pork on the **Farmer's Delight Cutting Board** to make the corresponding Kaleidoscope Cookery pork belly.
  - Cut raw or cooked beef on the same board for Kaleidoscope Cookery cow offal.
  - Prepare fish such as cod, salmon, and Tide's tuna on the board for **sashimi** and a fish bone.
  - Retired the Farm & Charm Cutting Board recipes.
  - Retired the Kaleidoscope Cookery Chopping Board recipes.
- **Jams**
  - Make **Bakery fruit jams** in the Farmer's Delight Cooking Pot using sugar and apples, strawberries, sweet berries, or glow berries.
  - Make **Bakery chocolate jam** in the same pot with chocolate truffles, milk, and sugar.
- **Tea and tea eggs**
  - The Kaleidoscope Cookery **Bamboo Tray** can dry Herbal Brews tea.
  - Farm & Charm silos can also dry Herbal Brews tea.
  - Successive drying turns fresh tea leaves into green, then oolong, then black tea.
  - Cook up to four **Tea Eggs** in the Kaleidoscope Cookery Stockpot using eggs and dried tea.
- **Sandwiches and other meals**
  - Make **Bakery meat sandwiches** with bread, cabbage, and cooked meat.
  - Make **Bakery grilled salmon sandwiches** with bread, cabbage, and cooked salmon.
  - Make **Bakery vegetable sandwiches** with bread, cabbage, and tomato.
  - Bread and jam make five servings of **Bread with Jam**.
  - A tray with assorted bread makes a **Bread Crate**.
  - **Raw Bamboo Tube Rice** uses bamboo, Farmer's Delight rice, and raw meat.
- **Ingredients and cooking defaults**
  - Recipes that call for a vanilla egg can use other supported eggs.
  - **Butter Tea Bags** now use Farm & Charm butter.
  - Kaleidoscope Cookery tea bags use the matching Herbal Brews leaves.
  - **Farmer's Delight Cooking Pot** recipes are enabled in the recipe book.
  - Mushroom stew, beetroot soup, and rabbit stew are stackable under the bundled Farmer's Delight settings.

#### Farming and Animal Care

- **Crops and farming tools**
  - Cut **wheat, barley, oats, or corn** on a Farmer's Delight Cutting Board for seeds or kernels and a chance at straw.
  - Mature Farm & Charm lettuce can drop a caterpillar.
  - The **rich soil** growth-boost chance increased from **20% to 80%**.
  - The **Wooden Silo** now uses logs, iron ingots, and a barrel.
  - Farmer's Delight tomato vines can be climbed using rope.
- **Animal feed**
  - Wheat, a carrot, and seeds make **chicken feed**.
  - Raw fish, raw chicken, and cooked beef make **cat food**.
  - Raw beef, cooked beef, and a bone make **dog food**.
  - Four portions of cat food and a sheet of paper make a **cat food bag**.
  - Four portions of dog food and a sheet of paper make a **dog food bag**.

#### Food Variety

- **Spice of Life Classic** makes repeated meals less nourishing.
- **Spice of Life Berry Edition**
  - **Spice of Life Berry Edition** gives you three daily cravings once you've discovered enough foods.
  - You can reroll unfinished cravings.
  - Completing cravings can award bonuses such as movement speed or extra health.
  - Meeting all three cravings for three consecutive days earns a streak reward.

#### Ingredient and Dish Replacements

| Removed or replaced | Use in v0.6.0-alpha |
| --- | --- |
| Kaleidoscope Cookery rice | Farmer's Delight rice |
| Kaleidoscope Cookery cooked rice | Farmer's Delight cooked rice |
| Kaleidoscope Cookery rice panicles | Farmer's Delight rice panicles |
| Kaleidoscope Cookery lettuce | Farm & Charm lettuce |
| Kaleidoscope Cookery tomatoes | Farmer's Delight tomatoes |
| Farm & Charm flour | Kaleidoscope Cookery flour |
| Rustic Delight cooking oil | Kaleidoscope Cookery oil |
| Naturalist fat | Kaleidoscope Cookery oil |
| Kaleidoscope Cookery raw dough | Farmer's Delight wheat dough |
| Farm & Charm raw pasta | Farmer's Delight raw pasta |
| Kaleidoscope Cookery raw small meat cuts | Farmer's Delight raw chicken cuts |
| Kaleidoscope Cookery cooked small meat cuts | Farmer's Delight cooked chicken cuts |
| Farmer's Delight fried egg | Kaleidoscope Cookery Fried Egg |
| Farmer's Delight fried rice | Kaleidoscope Cookery Delicious Egg Fried Rice |
| Kaleidoscope Cookery dried tea leaves | Herbal Brews dried green, oolong, or black tea, depending on the recipe |
| Herbal Brews Copper Tea Kettle | Kaleidoscope Cookery's Copper Tea Kettle for its teas, or the regular Herbal Brews Tea Kettle for Herbal Brews drinks |
| Brewin' & Chewin' sweet berry jam | Bakery sweet berry jam |
| Brewin' & Chewin' glow berry marmalade | Bakery glow berry jam |
| Brewin' & Chewin' apple jelly | Bakery apple jam |
| Bakery apple pie and slices | Farmer's Delight apple pie and slices |
| Farm & Charm Onion Soup | Farmer's Delight Onion Soup |
| Brewin' & Chewin' Creamy Onion Soup | Farmer's Delight Onion Soup |

#### Other Disabled Items

- **Horns**
  - Disabled vanilla goat horns.
  - Disabled Horseman's Copper Horn.
- **Tools and supplies**
  - Disabled Farm & Charm cleavers.
  - Disabled the Farm & Charm seeder.
  - Disabled Herbal Brews tea-leaf storage blocks.
  - Disabled Naturalist's cooked egg.
  - Disabled the Spice of Life wicker basket.
- **Kaleidoscope Cookery**
  - Disabled Kaleidoscope Cookery wild rice.
  - Disabled Kaleidoscope Cookery seeds for tomatoes, lettuce, and tea.
  - Disabled Kaleidoscope Cookery fresh tea leaves.
  - Disabled Kaleidoscope Cookery lamb chops.
  - Disabled Kaleidoscope Cookery's tomato platter.
- **Meals and drinks**
  - Disabled the Farmer's Delight and Display Delight versions of bacon and eggs.
  - Disabled Farm & Charm roasted chicken.
  - Disabled Bakery's grilled bacon sandwich.
  - Disabled Brewin' & Chewin' vodka.
  - Disabled Brewin' & Chewin' Bloody Mary.

### Pottery and Decorative Crafting

- **Pottery**
  - Handcrafted terracotta bowls, cups, plates, and four pot styles are now made from terracotta at **Lili's Pottery Table**.
  - Removed the crafting-table recipes for those terracotta items.
- **Furniture**
  - Removed Kaleidoscope Cookery's duplicate wooden chairs in favor of Handcrafted chairs.
  - Removed Kaleidoscope Cookery's duplicate wooden tables in favor of Handcrafted tables.
- **Gifts and packaging**
  - Make an **Envelope Paper Box** with a ring of eight paper.
  - Make a **Chocolate Box** with an Envelope Paper Box and four Bakery chocolate truffles.
- **Building**
  - Walls can now connect to wall signs.
  - Removed Vinery's dark cherry fence-gate recipes.
  - Removed Vinery's dark cherry stripping recipes.

### Fishing Progression

- **Fishing rods**
  - Upgrade Tide rods at the smithing table in order **Stone → Iron → Gold → Crystal → Diamond**.
  - Each upgrade uses the previous rod, string, and the corresponding material. The crystal step uses amethyst.
- **Fishing equipment and journal**
  - Make a **Fish Finder** with an Echo Shard, Lunar Calendar, Depth Meter, Climate Gauge, and Weather Radio.
  - Removed Tide's regular and enchanted Pocket Watches.
  - New players no longer receive Tide's fishing journal automatically when they join a world.

### Tools and Armor

- **Copper**
  - **Copper gear** now sits between stone and iron in progression.
  - Use a copper pickaxe or better to harvest iron ore.
- **Gold**
  - **Gold tools** instantly break gold-related blocks.
  - Each piece of **gold armor** adds **10% movement speed**, up to **40%** with a full set.
- **Tool Slots**
  - **Tool Slots** store a pickaxe, axe, shovel, hoe, and sword outside the hotbar.
  - Stored tools equip automatically for actions such as mining, digging, stripping logs, making paths, or tilling soil.
  - The stored sword can equip automatically when PvP Flag is active.
  - The selected tool stays equipped for three seconds by default.
  - A fading indicator beside the hotbar shows the active tool.
  - Tool Slots are hidden in Creative by default.

### Lavendre Core

- **Lavendre Core v1.3.0** is bundled as a required modpack dependency starting with **v0.6.0-alpha**.

### Quality of Life

#### Inventory and Building

- **Mouse Tweaks**
  - **Mouse Tweaks** adds click-and-drag shortcuts for picking up matching items.
  - **Mouse Tweaks** also lets you transfer items between inventories with the scroll wheel.
- **Carry On**
  - **Carry On** lets you move filled chests and barrels.
  - Carry On supports Handcrafted shelves, nightstands, counters, cupboards, and drawers.
  - Carry On supports Farmer's Delight cabinets.
  - Sneak and right-click with empty hands to pick up a supported container.
  - Players can no longer be picked up using Carry On.
  - Villagers can no longer be picked up using Carry On.
  - Carry On pickups are disabled for NiftyCarts.
  - Baby mobs follow the adult pickup restrictions.
  - Carry On entity stacking is disabled.
- **Drop Confirm** protects more cooking tools, including the Bakery bread knife, Farmer's Delight knives, and selected Kaleidoscope Cookery tools.
- **Creative inventory**
  - Restored access to the vanilla Creative inventory.
  - Reorganized Creative tabs for food, tools, spears, and the new mods.
  - Added a **Workshops & Food Processing** Creative tab for workstations and cookware.
- Farmer's Delight stoves are placed unlit.
- **Axiom**
  - **Axiom** defaults to vanilla movement controls.
  - Axiom uses familiar copy, paste, undo, and redo shortcuts by default.
  - Opening Axiom's context menu no longer switches you to Creative.

#### Discovery and Controls

- **Field Guide**
  - Open the **Field Guide** from the inventory or pause menu.
  - The separate Field Guide item is disabled.
  - The Field Guide lens item is disabled.
  - Field Guide scans award XP.
  - A spyglass can scan subjects at a distance.
  - Exposure photos can unlock Field Guide entries.
  - The Field Guide remembers the last screen you opened.
  - The Field Guide shows discovery dates.
  - The Field Guide displays season icons.
- **Recipe browser**
  - **EMI** marks undiscovered items, fluids, and effects with question marks in Survival.
  - EMI has wider recipe browser sidebars.
  - EMI groups variants such as spears, ships, stagecoaches, raw fish, benches, pots, shelves, trophies, paintings, and string lights.
  - EMI removes Vinery's wine and bottle groups.
- **Zoom**
  - **Cinematic Zoom** replaces Zoomify and uses **C** as the default zoom key.
  - **Xaero's World Map** lets you zoom freely in either direction.
- **Backpacks**
  - Press **N** to manage and equip backpacks.
  - Press **B** to open the equipped backpack.
- **Small Ships controls**
  - Small Ships uses **R** for sail controls.
  - Small Ships uses **F** for the cannon-barrel action.
- **Gliders**
  - Gliders can't deploy during Creative flight.
  - Glider updrafts are disabled in the Nether.

#### Menus and HUD

- **Screen layouts**
  - Refreshed the title screen.
  - Refreshed the intro screens.
  - Refreshed the pause menu.
  - Expanded the About screen.
  - Refreshed the Creative inventory screen.
  - Redesigned the QuestLog screen.
  - Added a custom quest detail layout.
  - The loading screen rotates through wallpapers.
- **Inventory tips and menu links**
  - Hover over the inventory's **Tips** icon to see recipe shortcuts.
  - Removed the CIT Master Catalog prompt from the title screen.
- **Scrolling**
  - The hotbar scrolls smoothly.
  - Hotbar scrolling wraps between the first and last slots.
  - Chat, Creative, and menu lists have smooth scrolling.
- **HUD and tooltips**
  - Repositioned Jade's information overlay.
  - Increased the range of Jade's information overlay.
  - Jade hides names you haven't discovered in the Field Guide yet.
  - **Stylish Effects** places status icons farther down the screen.
  - Hid the **Stuttering Screen Protection** FPS counter.
  - Crouching over dropped loot no longer opens its tooltip.

### Visuals

- **Bundled resource packs**
  - The pack now bundles **Mizuno's 16 Craft JE+CIT**.
  - The pack now bundles **Ghoulcraft 2.1**.
  - **Hyper Punchy** replaces the Move Those Hands! animation add-on.
- **Resource-pack visibility and updates**
  - **Mizuno's Emissive Ores** is visible in the resource-pack menu.
  - **Fresh Animations** updates to **1.11.2**.
  - **Mizuno x Fresh Animations** updates to **5.1**.
  - **Mizuno's Better Crops** updates to **1.3**.
- **Fog and clouds**
  - **Modulation** uses its improved fog setting.
  - **Modulation** uses the updated extended-cloud range setting.
- **Wavey Capes** uses wind-driven cape movement by default.

### Behind the Scenes

- **CIT Ledger v1.0** now downloads through the Modrinth manifest.
- **Olafs Relatively Placed Blocks**
  - **Olafs Relatively Placed Blocks** moves to the Modrinth manifest.
  - **Olafs Relatively Placed Blocks** updates to **v2.0.2**.

<details>
<summary>Additional config changes</summary>

#### Client Defaults

- **Audio**
  - Default music volume rises from about 6% to 11%.
  - The Neutral Creatures sound category is muted by default.
  - The music toast is disabled by default.
- **Keybinds**
  - Jade settings move from Numpad 0 to **J**, which is also assigned to QuestLog in the shipped defaults.
  - The separate voice-chat disable key is now unbound.
  - The new **Quick Skin** favorites action ships unbound.
  - The **Spice of Life** ability actions ship unbound.
- **FancyMenu**
  - **FancyMenu** updates button and slider styling.
  - FancyMenu loads menu music from bundled resources.
  - FancyMenu's intro settings ignore animation loops.
  - Focused FancyMenu input fields use updated border colors.
  - Updated the FancyMenu layout for the CIT Ledger.
  - Updated the FancyMenu layout for the recipe editor.
- **Immersive Hotbar**
  - **Immersive Hotbar** adds tilt while scrolling.
  - Immersive Hotbar disables its item-drop animation.
- **Stagecoach**
  - **Stagecoach** uses a simplified travel screen.
  - Stagecoach enables effects for discovering a stop.
  - Stagecoach enables effects for placing a stop.
- **Spice of Life**
  - **Spice of Life** uses a compact cravings display.
  - Spice of Life ships food categories such as fruit, grain, and soups.
  - Hold **Shift** for extended Spice of Life food details.

#### Server and Pack Defaults

- **ServerCore**
  - **ServerCore** sets autosaves to five-minute intervals.
  - ServerCore configures how far away entities continue to tick.
  - ServerCore configures spawn limits.
  - ServerCore merges nearby item drops in a small radius.
  - ServerCore merges nearby XP in a small radius.
  - ServerCore caches ticking chunks.
  - ServerCore speeds up biome lookups.
  - ServerCore optimizes command block processing.
  - ServerCore skips duplicate fluid ticks.
- **Chunk loading, ticking, and structure layout**
  - **Very Many Players** disables asynchronous chunk loading on login and for certain commands.
  - **TT20** disables random-tick acceleration.
  - **Structure Layout Optimizer** removes repeated entries when choosing structure pieces, so layouts can differ on the same seed.
- **Bundled packs**
  - **Resource Pack Overrides** adds the bundled resource pack to the default load order.
  - **Paxi** adds the bundled datapack to the default load order.
- **Shared overrides**
  - **PvP Flag** settings now ship in the shared overrides.
  - **Iridium** settings now ship in the shared overrides.
  - **Loot Journal** settings now ship in the shared overrides.
  - **Obscure Tooltips** settings now ship in the shared overrides.
- **Version reporting**
  - **Better Compatibility Checker** reports v0.6.0-alpha.
  - The update checker switches to the alpha release channel.

</details>

<div align="center">
<img src="https://cdn.modrinth.com/data/cached_images/44f3fd23eaabfcf7f4d7079a245952c5216d55db.png" alt="">
</div>

## Full Mod List

### Added (34)

<details>
<summary>Mods</summary>

- Advanced Core Info (ACI)
- Advanced Loot Info (ALI)
- Ancient Remnants: Monoliths
- Blooming Biosphere
- Cinematic Zoom (Fabric)
- CliffTree
- Concurrent Chunk Management Engine (Fabric)
- Diegesis
- EMIDiscovery
- Fast Noise
- Feelix's Stagecoach
- Hands-On Delight
- Inline
- Inline Tooltips
- Kaleidoscope Compat
- Kaleidoscope Cookery Refabricated
- Kaleidoscope Tavern Refabricated
- Lavendre Core
- Lavendre Guard
- Mouse Tweaks
- ServerCore
- Small Ships
- Sparse Structures
- SpawnFilter
- Spice of Life: Berry Edition
- Spice of Life: Classic Edition
- Structurify - Structure Control
- Stuttering Screen Protection
- Tectonic
- TT20 (TPS Fixer)
- Very Many Players (Fabric)
- ZConfig
- [Compatibility] Blooming Biosphere & Tectonic
- [Let's Do] Foundation

</details>

### Removed (10)

<details>
<summary>Mods</summary>

- Continents
- Inventory Essentials
- Ksyxis
- Noisium
- Overlapless
- Persistent Inventory Search
- Sawmill
- William Wythers' Overhauled Overworld
- Zoomify (Zoom)
- [Let's Do] Vinery

</details>

### Updated (69)

<details>
<summary>Mods</summary>

- 3D Skin Layers
- AmbientSounds
- Axiom
- Bathymetry
- Collective
- CreativeCore
- Cubes Without Borders
- Data Anchor
- DBTools for Axiom
- Double Doors
- EMF Compat: Core
- EMF Compat: Exposure
- EMF Compat: Gliders
- EMF Compat: WATUT
- EMI Loot
- Enhanced Celestials 2: Core
- Enhanced Celestials 2: Shader Support
- Entity Culling
- Envelope
- Exposure
- Exposure: Space
- Fabric API
- Fabric Language Kotlin
- Fancy World Animations [FWA]
- FancyMenu
- Field Guide
- Geckolib
- Gravestones
- Immersive Hotbar
- Iris & Oculus Search
- Ixeris
- Ji AFK Cinematic
- Midnight Thoughts
- Modulation
- Moog's Glow Up
- More Culling
- MRU
- Naturalist
- Not Enough Animations
- Not Enough Recipe Book [NERB]
- Olafs Relatively Placed Blocks
- Optimized Block Entities [OBE]
- Particle Rain
- Particular ✨ Reforged
- Penchant
- Platform
- Punchy!
- QuestLog
- Quick Skin
- quick pack
- Raise Sound Limit Simplified
- Recreative
- Refield
- Reliable EMI (REMI)
- Reliable Gliders
- Reliable Recipes
- Reliable Remover
- Reliable Replacer
- Scholar
- Shoulder Surfing Reloaded
- Simple Voice Chat
- Sodium Extra
- Sound Physics Remastered
- Structure Layout Optimizer
- Vanilla Backport
- Villager Names
- [ETF] Entity Texture Features
- [Let's Do] Bakery - Farm&Charm Compat
- [Let's Do] Farm & Charm

</details>

## Resource Packs and Shaders

<details>
<summary>Changes</summary>

#### Added

- Hyper Punchy
- Mizuno's 16 Craft JE+CIT 1.21.1-1.0-LC
- [MEGA] Ghoulcraft 2.1

#### Removed

- Mizuno's x [Let's Do] Vinery
- Move Those Hands! - Punchy Animation Addon

#### Updated

- Fresh Animations
- Mizuno x Fresh Animations
- Mizuno's Better Crops
- MakeUp - Ultra Fast shader

</details>
