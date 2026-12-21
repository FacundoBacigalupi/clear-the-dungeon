# TODO

## High
- [ ] Stop tracking the 100 MB executable in git: publish it in GitHub Releases and add `builds/` to `.gitignore`.
- [ ] Delete the stray `scenes/main.tscn*.tmp` files and ignore `*.tmp`.
- [ ] Unit tests for `GameState` (attack validation, uncovering, each variation).

## Medium
- [ ] Split `game_state.gd` (about 880 lines): king abilities and messages into their own files.
- [ ] Derive the unused `ROW_*_AMOUNT` / `ROW_PATTERN` constants from `LayoutConfig`, or remove them.
- [ ] Save best score per layout and variation.
- [ ] Undo last placement.

## Ideas
- [ ] Card art, animations and sound.
- [ ] Seeded or daily dungeon.
- [ ] Web and Android exports.
