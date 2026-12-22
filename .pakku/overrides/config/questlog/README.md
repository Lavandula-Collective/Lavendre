# Lavendre Quest Guide

Lavendre's quests introduce features, record discoveries, and reveal parts of the world's story. You can customize which quests are available in your own instance.

## Where the files are

Open your Minecraft instance folder and look inside:

- `config/questlog/quests/` — individual quest JSON files.
- `config/questlog/chapters/` — chapter JSON files, which define chapter names, icons, and their order.

Make a backup before editing. Close Minecraft first, make your changes, then restart it. On a multiplayer server, the server owner must edit the server's quest files; changing your client files alone does not disable the server's quests.

## Quest filenames and chapters

Each quest filename begins with its chapter's prefix. For example, `tat-hands_in_clay.json` belongs to **The Artisan's Touch**.

| Chapter | Quest filename prefix | Chapter file |
|---|---|---|
| Adventurer's Handbook | `g-` | `main.json` |
| Tutorials | `tut-` | `tutorials.json` |
| The Gentle Harvest | `tgh-` | `the_gentle_harvest.json` |
| A Tale of Flavors | `atof-` | `a_tale_of_flavors.json` |
| A Baker's Tale | `abt-` | `a_bakers_tale.json` |
| A Fisherman's Tale | `aft-` | `a_fishermans_tale.json` |
| The Artisan's Touch | `tat-` | `the_artisans_touch.json` |
| Moments Worth Keeping | `mwk-` | `moments_worth_keeping.json` |
| Beyond the Garden Gate | `btgg-` | `beyond_the_garden_gate.json` |
| A Place to Call Home | `aptch-` | `a_place_to_call_home.json` |
| Letters from Afar | `lfa-` | `letters_from_afar.json` |
| Lullaby of the New Moon | `lnm-` | `lullaby_of_the_new_moon.json` |

The rest of a filename identifies the quest. For example, `atof-fried_egg.json` is the Fried Egg discovery, and `lnm-blue_moon.json` is the Blue Moon discovery.

Inside a quest file:

- `title` is its displayed name.
- `chapter` identifies its chapter by the chapter filename without `.json`.
- `sort_order` controls its position in that chapter. Filenames do not control the displayed order.
- `requirements` and, where present, `prerequisites` control when it becomes available.
- `objectives` define what completes it.
- `rewards` define what it gives you.

Progression quests appear before discoveries in the chapters that contain both. A discovery can remain invisible until you encounter its item or event, so a short quest list does not necessarily mean files are missing.

## Remove an individual quest

1. Find its file in `config/questlog/quests/`. Open it in a text editor and check `title` if you are unsure which quest it is.
2. Move the file into a backup folder **outside `config/questlog/`**. You can delete it instead if you have a backup.
3. Check whether any remaining quests require it, then restart Minecraft or the server.

A quest's ID is `questlog:` followed by its filename without `.json`. For example, `tat-hands_in_clay.json` has the ID `questlog:tat-hands_in_clay`. Search the remaining quest files for that exact ID to find references to it.

If a remaining quest requires a removed quest, its progression can become blocked. Either keep the prerequisite, remove the dependent quests too, or carefully update their conditions. Shared introductions can affect several chapters: **The First Ingredient**, for example, is required by many cooking, baking, and artisan quests.

The `hidden` and `hide_when_completed` settings control visibility; they do not disable a quest's objectives or rewards. Moving its file out of the quest folder is the straightforward way to remove it.

## Remove an entire chapter

1. Move all quests with that chapter's prefix out of `config/questlog/quests/`.
2. Move its matching chapter file out of `config/questlog/chapters/`.
3. Check remaining quests for references to the removed quest IDs, then restart.

For example, to remove **A Baker's Tale**, move all `abt-*.json` quest files and the chapter file `a_bakers_tale.json` into your backup folder.

Removing only the chapter file does not remove its quests. The Adventurer's Handbook and Tutorials explain useful features, while Lullaby of the New Moon contains central lore; keep those if you want that guidance and story to remain available.

## Creative play or no quests

If you mainly play in Creative and do not want the quest system, you can disable **QuestLog** in your launcher's mod list while the game is closed. You do not need to remove its quests one by one.

Disabling QuestLog also removes access to its tutorials, lore, and quest rewards, including starting supplies provided through quests. **Lavendre Core is separate and should stay enabled**; its other features do not require QuestLog.

## Restoring your changes

To restore a quest or chapter, return the original files to their matching folders and restart. Keep the original filenames: renaming a quest changes its ID and can break references or its connection to saved progress.

Moving or restoring quest definitions is not a progress-reset tool and does not undo rewards already received. Keep your backups and a note of your changes, since a modpack update may restore the default quest files.
