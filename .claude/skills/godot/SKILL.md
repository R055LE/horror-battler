---
name: godot
description: Use when changing or debugging Horror Battler's Godot scene, GDScript, combat events or web export.
---

# Godot checks for Horror Battler

Read `AGENTS.md` at the project root for the file map and CI commands.
Choose the checks that cover the change.

- **Scene or UI.** Open `scenes/main.tscn`. Most controls are built by
  `_build_ui()` at runtime. Check the running scene before adding nodes.
  In scene or resource text, match each `ExtResource("id")` to its
  `ext_resource` entry. Keep GDScript expressions such as `preload()` in
  scripts. Reopen edited scenes and resources in Godot.
- **Roster or shop.** Check the unit key in `UnitData.UNITS` against shop
  offers and enemy lineups. Try buying a duplicate on a full bench,
  swapping two slots, selling and rerolling. Check gold and upgrades.
- **Combat.** Compare the log from `Combat.resolve()` with the visible
  playback. For misplaced hits or deaths, check the side and slot in
  each event against `player_initial` and `enemy_initial`. Verify that
  shop input stays disabled during combat and returns on the next round.
- **Round progression.** Check a win, a loss with surviving enemies,
  the final round and restart. Check that streak bonuses and health
  carry over between rounds and reset on restart.
- **Web export.** Check the Web preset and the release workflow together.
  Keep the editor-only MCP addon and its autoload out of the public build.

Run the import and startup checks from `AGENTS.md`. Report which interactions
you exercised and which checks still need an editor or CI run.
