# Known issues and what needs testing

[Under the Mountain](README.md) · **[Download v1.00.6](https://github.com/SolanaTorlin/under-the-mountain/releases/download/v1.00.6/Under_the_Mountain-v1.00.6.zip)** · [Installation](INSTALLATION.md) · [Illustrated tour](presentation/README.md) · [Guide](guide/README.md)

**[Report a bug](https://github.com/SolanaTorlin/under-the-mountain/issues/new?template=bug_report.yml)** · **[Suggest an improvement](https://github.com/SolanaTorlin/under-the-mountain/issues/new?template=suggestion.yml)** · [Browse issues](https://github.com/SolanaTorlin/under-the-mountain/issues)

## Needs a full campaign

These were written and checked file by file, but not yet played through:

- **The Broken Oaths** disaster and **Coup of the Holds** from start to end.
- **Underhill** and the last two stages of the crown (*The Crown Reforged*, *Aul-Dwarov Restored*).
- **The Copper Harbour** saga, when Ovdal Tûngr belongs to someone else.
- The **lore sagas**: each fires once per game for the player, so most have only been seen from the console.
- **Restore a Hold** on a nation that never existed in the game.

## Known rough edges

- The Dwarovkron window was rebuilt for v1.00.6: tell me if a tab does not switch, or if a text overflows its box at your resolution.
- Some events of AKT and Anbennar keep their own picture sizes; if an event window looks broken, a screenshot helps.
- After an Anbennar or AKT update, the copied files (ideas, ages, governments, the top bar) may lag behind until the next release.

## Testing from the console

`event utm_lore.10` (and `.20`, `.30`...) starts a lore saga. `event utm_saga.1` starts the Griffon and the Hammer. `event utm.20` opens Bind a Hold.

If something breaks, `Documents/Paradox Interactive/Europa Universalis IV/logs/error.log` usually says why. Attach it to [a bug report](https://github.com/SolanaTorlin/under-the-mountain/issues/new?template=bug_report.yml).
