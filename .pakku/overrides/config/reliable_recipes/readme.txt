Lavendre modifies crafting recipes and recipe types to override, remove, or replace their inputs, outputs, or workstations to support the pack's intended gameplay.

You may modify these files to suit your own preferences or personal server configuration. Do not modify them if you want to retain Lavendre's intended gameplay.

/cooking ingredients
- bacon.json - Replaces the bacon input and output from LD:FC with the equivalent FD items.
- butter_tea_bag.json - Replaces the oil input from K:C butter tea bag to LD:FC butter.
- chicken_cuts.json - Replaces the raw chicken parts and cooked chicken parts input and output from LD:FC and K:C with the equivalent FD items.
- dough.json - Replaces the dough input and output from LD:FC and K:C with FD wheat dough. Removes the FD and UD alternative wheat dough recipes, making the LD:FC crafting bowl method the standard.
- egg.json - Replaces minecraft egg inputs with all egg types using #c:eggs tag.
- flour.json - Replaces the flour input and output from LD:FC with K:C flour.
- fried_egg.json - Replaces the fried egg input and output from FD with the equivalent K:C items.
- fried_rice.json - Replaces the fried rice input from FD with the equivalent K:C item.
- minced_beef.json - Replaces the minced beef input and output from LD:FC with the equivalent FD items.
- oil.json - Replaces the cooking oil input and output from LD:FC with K:C oil. Removes RD cooking oil fried rice tag and applies it to K:C oil instead.
- pasta.json - Replaces the pasta input and output from LD:FC with the equivalent FD items.
- rice.json - Replaces the rice input and output from K:C with the equivalent FD items.
- tea_leaves.json - Replaces tea leaves from K:C to LD:HB equivalent.

/items
- bakery_jam_cooking.json - Removes the LD:B Cutting Board recipe type from all recipes that use it, effectively removing the workstation from those recipes.
- fc_cutting_board.json - Removes the LD:FC Cutting Board recipe type from all recipes that use it, effectively removing the workstation from those recipes.
- fc_pot_cooking.json - Removes the LD:FC Cooking Pot recipe type from all recipes that use it, effectively removing the workstation from those recipes.
- hide.json - Adds CraftTweaker defined #lavendre:leather_alt item tag to leather alternatives.
- kc_chopping_board.json - Removes the K:C Cutting Board recipe type from all recipes that use it, effectively removing the workstation from those recipes.
- rolling_pins.json - Replaces selected crafting inputs for LD:B rolling pin.
- ropes.json - Replaces the rope input and output from LD:FC with the equivalent FD items. Removes the Comforts alternative rope recipe and the LD:FC rope recipe.
- straw_bale.json - Replaces the rice panicle input and output from K:C with the equivalent FD items.

/plants
- coffee.json - Replaces the coffee bean input and output from LD:HB with the equivalent RD items. Replaces the manual coffee bean input for the LD:HB milk coffee drink with the LD:HB coffee drink, adopting RD's manual crafting/conversion method. Removes the default LD:HB milk coffee drink recipe in favor of a data-driven recipe using LC:DP.
- corn_kernel.json - Removes LD:FC recipe for kernels to favor a custom cutting board recipe.
- lettuce.json - Replaces the lettuce input and output from K:C with the equivalent LD:FC items.
- onion.json - Replaces the onion input and output from LD:FC with the equivalent FD items.
- tomato.json - Replaces the tomato input and output from LD:FC and K:C with the equivalent FD items.

/recipes
- ALl custom recipes from removed workstations are stored here.