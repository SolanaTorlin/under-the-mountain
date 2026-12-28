# Compatibility

[Under the Mountain](README.md) · **[Download v1.00.6](https://github.com/SolanaTorlin/under-the-mountain/releases/download/v1.00.6/Under_the_Mountain-v1.00.6.zip)** · [Installation](INSTALLATION.md) · [Illustrated tour](presentation/README.md) · [Guide](guide/README.md)

## Required

Anbennar, Ancient Knowledge & Technologies (Dwarven Knowledge), Doge's Goods & Buildings and its AKT patch. See [Installation](INSTALLATION.md).

## Already included

These mods are bundled into Under the Mountain, with their authors' permission. **Do not load them with it**, or their files will load twice:

- [Hold of Amldihr ADMC](https://steamcommunity.com/sharedfiles/filedetails/?id=3586907824) (the Amlharaz, the hold restoration, the reforms, the Holds estate pieces this mod uses)
- [GUIbennar: Reborn](https://steamcommunity.com/sharedfiles/filedetails/?id=3738185020) and the [AKT + GUIbennar: Reborn patch](https://steamcommunity.com/sharedfiles/filedetails/?id=3844958412)
- [Quality of Life Interface Tools: Anbennar](https://steamcommunity.com/sharedfiles/filedetails/?id=3571511477) and the [QoL Tools x AKT x GUIbennar Reborn patch](https://steamcommunity.com/sharedfiles/filedetails/?id=3858813594)
- [Anbennar - More Artillery Names](https://steamcommunity.com/sharedfiles/filedetails/?id=3136132030) and the [AKT + More Artillery Names patch](https://steamcommunity.com/sharedfiles/filedetails/?id=3844958221)
- [Anbennar - Dwarven Monuments](https://steamcommunity.com/sharedfiles/filedetails/?id=2791499822) and the other Anbennar monument packs it merges
- [1.37 Doge's Anbennar - Ideas & Policies](https://steamcommunity.com/sharedfiles/filedetails/?id=2738561219): the six groups and their policies are inside

## Recommended

- **All Dwarven Missions Combined - Continued.** Under the Mountain is built and tested with it: its government file is the base for ours.
- **Doge's Estate System**, **Dwarven Unit Models**, **Anbennar Flavour Music**.

## Known conflicts

- **Heirs of Aul-Dwarov.** A dwarven campaign built on many of the same sources (Hold of Amldihr, Ancestors' Guidance, the Holds estate, Doge, the interface mods). The two overwrite dozens of the same files, and together they come close to EU4's limit on flag names. Do not load both. Heirs is a scripted campaign for one company; Under the Mountain is a mode for every dwarven realm. They are made to be played separately.
- **Mods that rewrite `interface/topbar.gui`, `interface/provinceview.gui` or `common/governments/00_governments.txt`** will hide the crown window, the hold illustrations or the reforms. Load Under the Mountain after them.
- **Sarhal Monuments** rewrites `00_scripted_triggers.txt`; Under the Mountain leaves that file alone and works with it.

## After an Anbennar or AKT update

Under the Mountain copies a few of their files (ideas, ages, diplomatic actions, governments, the top bar). After a big update, wait for a new release before continuing a campaign: the copies may be out of date until then.
