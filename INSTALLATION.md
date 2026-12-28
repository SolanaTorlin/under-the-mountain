# Install Under the Mountain v1.00.6

[Under the Mountain](README.md) · **[Download v1.00.6](https://github.com/SolanaTorlin/under-the-mountain/releases/download/v1.00.6/Under_the_Mountain-v1.00.6.zip)** · [Installation](INSTALLATION.md) · [Illustrated tour](presentation/README.md) · [Guide](guide/README.md)

**Early release, for new campaigns.** Tested on EU4 1.37 on Windows, single player. Saves made before you enable the mod will not work with it.

## 1. Get the mods

| Load order | Mod | Where |
| --- | --- | --- |
| 1 | Anbennar: A Fantasy Total Conversion | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1385440355) |
| 2 | Ancient Knowledge & Technologies, listed as **Dwarven Knowledge** in the launcher | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2967823492) |
| 3 | 1.37 Doge's Anbennar - Goods & Buildings | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2803852011) |
| 4 | AKT + Doge's Goods & Buildings - Compatibility Patch | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3844957212) |
| 5 | **Under the Mountain** | **[Under_the_Mountain-v1.00.6.zip](https://github.com/SolanaTorlin/under-the-mountain/releases/download/v1.00.6/Under_the_Mountain-v1.00.6.zip)** |

Recommended alongside: [All Dwarven Missions Combined - Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3534446875), [Doge's Estate System](https://steamcommunity.com/sharedfiles/filedetails/?id=2753053159), Dwarven Unit Models, [Anbennar Flavour Music](https://steamcommunity.com/sharedfiles/filedetails/?id=2621990856).

## 2. Install

1. Close EU4 and the launcher.
2. Extract the ZIP. Copy the folder and the `.mod` file next to it into your EU4 mod directory, names unchanged:

```text
Documents/Paradox Interactive/Europa Universalis IV/mod/
├── under_the_mountain.mod
└── under_the_mountain/
    ├── descriptor.mod
    ├── common/
    ├── events/
    ├── gfx/
    └── ...
```

If the launcher does not see the mod, check for a second folder level inside the one you copied, or a hidden `.txt` extension on the `.mod` file. It should contain `path="mod/under_the_mountain"`.

3. Make a new playset with the mods in the order above, Under the Mountain last. Remove the mods listed in [Compatibility](COMPATIBILITY.md#already-included): their content is already inside.

## 3. Start

Pick any dwarven hold in 1444. Arg-Ôrdstun and Verkal Gulan are good first games. Early on, an event asks whether to stay under the mountain: choose it, and the crown icon appears in the top bar.

<details>
<summary>What is in the ZIP</summary>

2827 files inside `under_the_mountain/`, plus the outer `under_the_mountain.mod`. The guides and this page are not in the ZIP; they live in this repository.

</details>

[All guides](guide/README.md) · [Report a bug](https://github.com/SolanaTorlin/under-the-mountain/issues/new?template=bug_report.yml)
