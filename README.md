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

## Good to know
- Kronos loads at most 64 custom scripts per match. Blackwing uses 12, so leave room if you run many mods.
- Maps are look-alike rebuilds made from BO7's own props; Kronos cannot load new 3D models.

## Releases
The files ship as GitHub releases, not in this repository. A release holds at most 1000 files, so each version is split over two tags (for example `v2` and `v2b`). The zip for a by-hand install is on the first one. See the release notes for what changed.

## Tools
The Blackwing tools (Studio, Map Maker, and the perk, hero, weapon, Easter egg, HUD and sound makers) are in [`tools/`](tools). Their source is Python 3.12 and their docs are in [`tools/docs`](tools/docs). The ready-to-run Windows `.exe` builds are on the [tools-v1 release](https://github.com/matthewgordy5678/blackwing-station-bo7/releases/tag/tools-v1). Keep all the .exe files in one folder and start `Blackwing Studio.exe`. To run from source: `py -3.12 -m pip install pillow lupa`, then `py -3.12 tools\tools\blackwing_studio.pyw`. Settings and optional parts are covered in [`tools/TOOLS_EXE_README.txt`](tools/TOOLS_EXE_README.txt), and licences in [`tools/THIRD_PARTY_exe`](tools/THIRD_PARTY_exe). The developer repository with the mod source is [blackwing-station-dev](https://github.com/matthewgordy5678/blackwing-station-dev). [EXCLUDED.md](EXCLUDED.md) lists what was left out and why.

## Credits
The Kronos team (launcher, Workshop, script loader), the Forge Tools / World Builder authors, the Kyber team (Battlefront III Alpha mod, used for the Map Maker's import test), and the BO3 community packs credited in the Blackwing Station BO3 Workshop mods.
