# Librarian Trade Finder Continued

**A fork of [Librarian Trade Finder](https://github.com/Greeenman999/LibrarianTradeFinder) by Greenman999.**

This fork is maintained and ported to Minecraft Java Edition **26.4–26.4.1** by **Mr_Lan123**. It is not the original project.

**Modification notice:** this fork was modified by Mr_Lan123 on **2026-12-27**. See [FORK_NOTICE.md](FORK_NOTICE.md) for the upstream revision and attribution.

Original project: [GitHub](https://github.com/Greeenman999/LibrarianTradeFinder) — [Modrinth](https://modrinth.com/mod/librarian-trade-finder)

## Features retained from the original mod

- Search for selected enchanted-book trades from a librarian villager.
- Select a lectern and librarian automatically or manually.
- Configure target enchantments, minimum level and maximum emerald price.
- Start or stop search using keybindings or `/tradefinder` commands.
- Optional legit mode, slow mode, axe durability protection and return-to-villager option.
- English, Russian, German and Simplified Chinese translations.

## One jar for Minecraft 26.4 and 26.4.1

Version `2.6.2+26.4-26.4.1` ships as a **single jar** that works on both Minecraft **26.4** and **26.4.1**:

- The mod is compiled against Minecraft `26.4` and Fabric API `0.169.4+26.4`.
- `fabric.mod.json` declares `"minecraft": ">=26.4 <=26.4.1"`.
- Every Minecraft / Fabric API class, method and field referenced by the mod was checked to exist in both the 26.4 and the 26.4.1 runtime.

## Minecraft 26.4 port notes

The port updates the project to the 26.4 toolchain and relevant client APIs (on top of the 26.3 port):

- Rendering no longer receives mouse coordinates or delta ticks: `Screen`, `Renderable`, `AbstractWidget`, `AbstractButton` and `AbstractSelectionList.Entry` now use `extractRenderState(GuiGraphicsExtractor)` / `extractContents(GuiGraphicsExtractor)` / `extractContent(GuiGraphicsExtractor, boolean)`. The mouse position is read from `GuiGraphicsExtractor#mouseX()` / `mouseY()`.
- `HudElement` (Fabric API `fabric-rendering-v1`) is now a functional interface whose `extractRenderState(GuiGraphicsExtractor)` takes only the graphics extractor; the rotation HUD element is registered with a single-argument lambda.
- `ResourceArgument.resource(...)` no longer takes a `CommandBuildContext`; the enchantment argument is built as `ResourceArgument.resource(Registries.ENCHANTMENT)` and read back with `ResourceArgument.getEnchantment(...)`.
- `Mth.clamp(int, int, int)` was removed; the scroll wheel price/level adjustment uses `Math.clamp(long, int, int)`.
- The mixin target `Connection#channelRead0(ChannelHandlerContext, Packet)` is unchanged in 26.4 / 26.4.1.
- Toolchain updates: Gradle Wrapper `9.9.4`, Fabric Loom `1.20.1`, Fabric Loader `0.20.1`, Fabric API `0.169.4+26.4`, Mod Menu `22.0.0-rc.3`.

The 26.3 port remains in the `26.3/` folder of the repository.

## Build in IntelliJ IDEA

1. Install a **64-bit JDK 25**.
2. Open this project folder (the folder containing `settings.gradle`) in IntelliJ IDEA.
3. Set **Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JVM** to JDK 25.
4. Allow Gradle to sync. The wrapper downloads Gradle 9.9.4 automatically.
5. Run the Gradle task **Tasks → build → build**, or run `gradlew.bat build` in the project root.
6. The mod jar is written to `build/libs/`. Minecraft 26.4 uses the non-obfuscated Loom pipeline, so the build does not run the old `remapJar` task.

## Version/toolchain

- Minecraft: compiled against `26.4`, works on `26.4` and `26.4.1`
- Java: `25`
- Fabric Loader: `0.20.1`
- Fabric Loom: `1.20.1`
- Fabric API: `0.169.4+26.4`
- Mod Menu (optional compile-only API): `22.0.0-rc.3`
- Gradle Wrapper: `9.9.4`

## Credits and license

- Original mod author: **Greenman999**.
- Fork author / maintainer: **Mr_Lan123**.
- Original repository and original work remain credited above.
- This fork retains the original **GNU General Public License v3.0 (GPL-3.0)**. See `LICENSE`.

This repository is a modified fork and must not be presented as the original Librarian Trade Finder.
