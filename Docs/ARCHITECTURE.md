# Architecture

![Architecture](images/architecture.svg)

`scenes/main.tscn` holds a single `Control` with `main.gd`. Every screen and widget is created from code.

| Script | Responsibility |
|---|---|
| `main.gd` | Creates one screen at a time and wires its signals |
| `main_menu_view.gd`, `rules_view.gd` | Menu and in-game rules |
| `layout_select_view.gd`, `variation_select_view.gd` | Game setup |
| `game_screen.gd` | Connects the views to `GameState`, keeps the current card selection, responsive layout |
| `board_view.gd`, `hand_panel.gd`, `side_panel.gd` | Draw the dungeon, hand and deck/hearts |
| `game_state.gd` | The whole rules engine (`RefCounted`, no UI) |
| `card_utils.gd`, `layout_config.gd`, `variation_config.gd` | Card values and static definitions |
| `ui_config.gd`, `ui_style.gd` | Sizes and colours |

## Data model
- A card is a `Dictionary` (rank, suit, type).
- `board_state[row][col]` is `{card, attack_cards}`.
- A slot is attackable when none of its blocking positions still holds a card (`_get_blocking_positions`).

## Flow
UI signal → `GameScreen` → a `GameState` method that validates and mutates, returning a message `String` → `_update_all_views()`.

## Adding things
- **Layout:** id, name, graphic and row widths in `layout_config.gd`.
- **Variation:** definition in `variation_config.gd`, behaviour in `game_state.gd`.
