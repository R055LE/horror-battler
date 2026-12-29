# Horror Battler

A playable Godot auto-battler. Buy cursed creatures, arrange a five-slot
bench and fight up to ten rounds. Keep the demo simple. `game-design-doc.md`
records the original concept. Check the scripts for current behavior.

## Where to work

- `project.godot` starts `scenes/main.tscn`. Its root runs
  `scripts/game_manager.gd`, which builds the UI in code and owns the shop,
  bench, gold, health and SHOP → COMBAT → RESULT state transitions.
- `scripts/unit_data.gd` defines the roster in `UnitData.UNITS`.
  `scripts/enemy_rounds.gd` builds enemy lineups from those keys.
- `scripts/combat.gd` resolves battles immediately. Pre-combat abilities run
  before the bonuses in `scripts/synergy.gd`. Keep UI and delays out of both.
- `scripts/combat_animator.gd` replays the snapshots and events with tweens.
  Keep the producer and playback code in sync when changing an event.

Use typed GDScript signatures, snake_case for variables, functions and signals,
PascalCase for classes, nodes and enums, and a leading underscore for private
functions. Use named constants and signals. Avoid parent chains, circular
dependencies and new autoloads. Keep new scripts focused.

## Checks

Use Godot 4.6.2 to match `.github/workflows/smoke-test.yml`. From the project
root, run the import before the startup check.

```bash
godot --headless --import
godot --headless --quit-after 5
```

If the executable is unavailable locally, report that and check the PR's
Godot headless smoke test. For gameplay changes, also play through the
affected interactions. A successful startup doesn't exercise combat.

## Git workflow

- Use a task branch and open a pull request after review and checks.
- Keep commit subjects imperative and under 72 characters.
- Let Godot generate import metadata. Keep `.godot/`, `.import/` and local
  exports out of commits.
- Pushing to `main` publishes the web build to GitHub Pages. Get explicit approval
  for the merge and deployment before merging or enabling auto-merge.
- Preserve the editor bridge exclusion in `export_presets.cfg` and
  `.github/workflows/deploy-web.yml`. See `SECURITY.md` for the release checks.
