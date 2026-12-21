# Clear the Dungeon

> 📚 Educational project, built with the help of AI.

A single-player card game made in **Godot 4**: defeat the face cards in the dungeon before your power deck or your hearts run out. Digital adaptation of the solitaire card game by **Mark S. Ball**.

![A game in progress](Docs/images/game.png)

| Main menu | Layout selection |
|---|---|
| ![Menu](Docs/images/menu.png) | ![Layouts](Docs/images/layouts.png) |

## Play

- **Windows:** run `builds/windows/ClearTheDungeon.exe`.
- **From source:** open `project.godot` with Godot 4.6 and press F5.

## Rules in 30 seconds

1. Each turn you draw 3 power cards.
2. Put 3 cards on an uncovered monster: the first two must add up to its power (J 11, Q 12, K 13) and the third must match its suit.
3. Ending the turn discards your hand and costs one heart per discarded card. You have 7.
4. Win by defeating every monster; your score is what is left in the power deck.

Full rules, controls and variations: [Docs/RULES.md](Docs/RULES.md).

## Features

- Five dungeon layouts, including a 14-card one with Jokers as loot.
- Optional variations: Boomer-Ace, Power Reserve, King special abilities.
- UI built entirely from GDScript.

## Documentation

- [Architecture](Docs/ARCHITECTURE.md)
- [Rules](Docs/RULES.md)
- [TODO](TODO.md)

## License

[MIT](LICENSE) © 2026 Facundo Bacigalupi. Third-party assets, models and libraries keep their own licenses.
