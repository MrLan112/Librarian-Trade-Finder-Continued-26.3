# 26.4–26.4.1 port notes

This file lists the compilation fixes needed to build `2.6.2+26.4-26.4.1` after updating the toolchain from Minecraft 26.3 to Minecraft 26.4:

1. `LibrarianTradeFinder` — Fabric API's `HudElement` is now a functional interface: `extractRenderState(GuiGraphicsExtractor)` takes only the graphics extractor (the `DeltaTracker` moved to `HudElement#update`). The rotation HUD element is registered with a single-argument lambda.
2. `ControlUi` — `Screen#extractRenderState(GuiGraphicsExtractor)` and `Screen#extractBackground(GuiGraphicsExtractor)` no longer receive mouse coordinates or delta ticks. Children are rendered via `Renderable#extractRenderState(GuiGraphicsExtractor)`.
3. `EnchantmentEntry` — `AbstractSelectionList.Entry#extractContent(GuiGraphicsExtractor, boolean)` replaces the old `(context, mouseX, mouseY, hovered, deltaTicks)` signature; the mouse position is read from `context.mouseX()` / `context.mouseY()`. `EditBox#extractRenderState(GuiGraphicsExtractor)` is called with the extractor only.
4. `EnchantmentEntry` — `Mth.clamp(int, int, int)` was removed in 26.4; the scroll-wheel price/level adjustment uses `Math.clamp(long, int, int)` instead.
5. `GrayButtonWidget` — `AbstractButton#extractContents(GuiGraphicsExtractor)` replaces the old `(context, mouseX, mouseY, deltaTicks)` signature.
6. `Commands` — `ResourceArgument.resource(...)` no longer takes a `CommandBuildContext`; the enchantment argument uses `ResourceArgument.resource(Registries.ENCHANTMENT)` and `ResourceArgument.getEnchantment(context, "enchantment")`.
7. `TradeFinder#searchSingle` — the single-enchantment start message now passes its two arguments (enchantment name and maximum price), so the `%s` placeholders in `commands.tradefinder.start.success-single` are filled in instead of being displayed literally.

Toolchain for this folder:

- Minecraft `26.4` (mod declares `"minecraft": ">=26.4 <=26.4.1"`)
- Fabric Loader `0.20.1`
- Fabric Loom `1.20.1`
- Fabric API `0.169.4+26.4`
- Mod Menu `22.0.0-rc.3`
- Gradle Wrapper `9.9.4`
- Java 25

The project version is `2.6.2+26.4-26.4.1`. The old 26.3 port remains in the `26.3/` folder.
