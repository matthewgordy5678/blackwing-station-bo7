# Blackwing Station (BO7, Kronos)

The Blackwing Station mod menu for Black Ops 7 Zombies through the Kronos launcher: 215 custom perks with a Wunderfizz grid and perk HUD, 735 heroes, relics, modes, a sandbox, real bot players and zombie teammates. Press **F7** in a Zombies match.

**Download:** [latest release](https://github.com/matthewgordy5678/blackwing-station-bo7/releases/latest) - [all releases](https://github.com/matthewgordy5678/blackwing-station-bo7/releases)

## Install

### From the Kronos Workshop (easiest)
1. Open the Kronos launcher and go to the **Workshop** page.
2. Install **Blackwing Station Menu**.
3. Turn it on in the **Library** page and fully restart the game.

### By hand (all 3 mods, pictures, music and voices)
1. Download `blackwing_menu_mod.zip` from the [latest release](https://github.com/matthewgordy5678/blackwing-station-bo7/releases/latest).
2. **Updating from v1?** Delete the folder `cod25\kronos\mods\blackwing_menu\scripts` first. The scripts are now packed into a few `zm_bwb_` files; old loose files would run twice.
3. Copy the `kronos` folder from the zip into your `cod25` folder and let it merge.
4. In the launcher's **Library**, turn on `blackwing_menu`, `blackwing_hud_styles` and `blackwing_rooms`. Turn on **Forge Tools** too if you want computer teammates.
5. Fully restart the launcher and the game.

## Controls
- **F7** (or Aim + D-pad Left): the Blackwing menu.
- **F9**: the Blackwing Pass.
- HUD themes: the game's own HUD option.
- Real bots: the **ADD BOT / ADD 4 / FILL BOTS / TEAM SIZE** buttons in the Zombies lobby.

## What works today
Tested in game on BO7 + Kronos v1.42 (11-30):
- **Our Maps, picked in the match:** F7 > PLAY > Our Maps > pick > Enter. The map switches on within seconds and moves you to its start. (Picking in the lobby does not carry into the match yet, so pick in the match.)
- **The Giant from real BO3 files**, read with GrayWolf, playable on Survival (Vandorn Farm).
- **Survival room streaming:** big maps load room by room as you walk, so they fit Survival's budget.
- **Perk grant queue:** BO7's own eternal-perk handler breaks when many perks arrive at once, so perks are now handed out in small bursts. "All perks" tested at 230 perks per player, no crash.
- **Starting Room mode** (Blackwing on Ashes).
- **Our modes on the ADDITIONAL MODES tab** in Select Match.
- **24 computer teammates** with the Bot Brain.
- Imports that pass: Harvest Feast, Mustafar, Naboo (Battlefront III Alpha) and Tantive.

## Map tool: what it does
The Map Maker brings a map's layout and gameplay (walls, doors, perks, Mystery Box, Pack-a-Punch, spawns) from BO3, Battlefront and other games into BO7 Zombies, built on top of a BO7 host map. Pick the map in the match with **F7**.

## Not possible yet
- **BO3 visuals (models and textures).** Kronos cannot load models, materials or zones, so imports are layout and gameplay only, drawn with BO7's own props. The tool already writes a handoff bundle for each map, ready for a future model loader.
- **Real player bots** crash BO7 Zombies; only zombie-kind computer teammates work.

## Good to know
- Kronos loads at most 64 custom scripts per match. Blackwing uses 12, so leave room if you run many mods.

## Releases
The files ship as GitHub releases, not in this repository. A release holds at most 1000 files, so each version is split over two tags (for example `v2` and `v2b`). The zip for a by-hand install is on the first one. See the release notes for what changed.

## Tools
The Blackwing tools (Studio, Map Maker, and the perk, hero, weapon, Easter egg, HUD and sound makers) are in [`tools/`](tools). Their source is Python 3.12 and their docs are in [`tools/docs`](tools/docs). The ready-to-run Windows `.exe` builds are on the [tools-v1 release](https://github.com/matthewgordy5678/blackwing-station-bo7/releases/tag/tools-v1). Keep all the .exe files in one folder and start `Blackwing Studio.exe`. To run from source: `py -3.12 -m pip install pillow lupa`, then `py -3.12 tools\tools\blackwing_studio.pyw`. Settings and optional parts are covered in [`tools/TOOLS_EXE_README.txt`](tools/TOOLS_EXE_README.txt), and licences in [`tools/THIRD_PARTY_exe`](tools/THIRD_PARTY_exe). The developer repository with the mod source is [blackwing-station-dev](https://github.com/matthewgordy5678/blackwing-station-dev). [EXCLUDED.md](EXCLUDED.md) lists what was left out and why.

## Credits
The Kronos team (launcher, Workshop, script loader), GrayWolf (offline game file reader, used for the BO3 imports), the BO7 modding community (the tip about BO7's eternal perk limit behind the perk grant queue), the Forge Tools / World Builder authors, the Kyber team (Battlefront III Alpha mod, used for the Map Maker's import test), and the BO3 community packs credited in the Blackwing Station BO3 Workshop mods.
