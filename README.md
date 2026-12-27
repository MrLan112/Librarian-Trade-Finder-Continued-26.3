# Librarian Trade Finder Continued

A fork of [Librarian Trade Finder](https://github.com/Greeenman999/LibrarianTradeFinder) by Greenman999, maintained and ported by **Mr_Lan123**.

This repository keeps each Minecraft port in its own folder:

| Folder | Minecraft versions | Mod version | Jar |
| --- | --- | --- | --- |
| [`26.3/`](26.3/) | 26.3 | `2.6.1+26.3` | `librarian-trade-finder-continued-2.6.1+26.3.jar` |
| [`26.4-26.4.1/`](26.4-26.4.1/) | **26.4 and 26.4.1** (one jar) | `2.6.2+26.4-26.4.1` | `librarian-trade-finder-continued-2.6.2+26.4-26.4.1.jar` |

## One jar for 26.4 and 26.4.1

The `26.4-26.4.1` build produces a single jar that works on both Minecraft **26.4** and **26.4.1**:

- Compiled against Minecraft `26.4` (non-obfuscated Loom pipeline) with Fabric API `0.169.4+26.4`.
- `fabric.mod.json` declares `"minecraft": ">=26.4 <=26.4.1"`.
- All Minecraft / Fabric API members referenced by the mod were checked against both the 26.4 and 26.4.1 runtimes.

## Features

- Search for selected enchanted-book trades from a librarian villager.
- Select a lectern and librarian automatically or manually.
- Configure target enchantments, minimum level and maximum emerald price.
- Start or stop search using keybindings or `/tradefinder` (`/tf`) commands.
- Optional legit mode, slow mode, axe durability protection and return-to-villager option.
- English, Russian, German and Simplified Chinese translations.

## Building

Each folder is a self-contained Gradle project using Java 25:

```powershell
# Minecraft 26.3
cd 26.3
.\gradlew.bat build

# Minecraft 26.4 - 26.4.1
cd ..\26.4-26.4.1
.\gradlew.bat build
```

The built jars are written to `build/libs/` of the respective folder. On Linux/macOS use `./gradlew build`.

GitHub Actions builds both folders through the matrix in [`.github/workflows/build.yml`](.github/workflows/build.yml).

## Port notes

- [26.3/README.md](26.3/README.md) and [26.3/BUILD-FIXES.md](26.3/BUILD-FIXES.md) — Minecraft 26.3 port.
- [26.4-26.4.1/README.md](26.4-26.4.1/README.md) and [26.4-26.4.1/BUILD-FIXES.md](26.4-26.4.1/BUILD-FIXES.md) — Minecraft 26.4–26.4.1 port.

## Credits and license

- Original mod author: **Greenman999**.
- Fork author / maintainer: **Mr_Lan123**.
- This fork retains the original **GNU General Public License v3.0 (GPL-3.0)**. See [`LICENSE`](LICENSE).

This repository is a modified fork and must not be presented as the original Librarian Trade Finder.
