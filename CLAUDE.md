# CLAUDE.md

Single-player card game in **Godot 4.6**, GDScript, Forward+ renderer, 1280×900.

## Rules
- Game logic lives only in `scripts/game_state.gd`; views never mutate state directly.
- UI is built in code. `scenes/main.tscn` is just the root.
- Typed GDScript, tabs, named constants instead of literals (including UI messages).
- `GameState` actions return a message `String` for the player.
- `builds/` is exported output: regenerate it with the "Windows Desktop" preset, never edit it.

## Docs
`Docs/ARCHITECTURE.md`, `Docs/RULES.md` (source of truth for behaviour), `TODO.md`.

## Verifying
No automated tests. Run the project in Godot and play the affected path.
