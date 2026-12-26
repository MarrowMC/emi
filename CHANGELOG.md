# Changelog

## 2026-12-26 v0.0.3

### Sidebars, Search & Inventory Integration

#### Bug fixes

- Restored the EMI sidebars, search bar, and `[EMI]` button over other mods' inventory screens (such as Farmer's Delight Cooking Pot, Tom's Simple Storage terminals, and Inmis backpacks) on Marrow `v0.3.11`, which reports screen ID `0` for screens of other mods.
- Tom's Simple Storage Crafting Terminal is recognized by its owner and container ID on Marrow `v0.3.11`, so recipe filling keeps working there.

## 2026-12-26 v0.0.2

### Highlights

- **Clean Mod Menu and Config Screens**: EMI now hides its `[EMI]` button, search bar, and sidebars on non-container `MarrowScreen`s such as Mod Menu, Controlling, and BetterF3, while keeping the overlay active on vanilla containers and modded inventory screens that publish slots.

### Sidebars, Search & Inventory Integration

#### Bug fixes

- Stopped treating zero-slot, empty-bounds, or full-viewport foreign `MarrowScreen`s (including screens where `Ui.menu_screen_info()` returns `.None`) as container overlays, preventing the `[EMI]` button and search bar outline from leaking under Mod Menu's footer buttons (refs [MarrowMC/marrow#938](https://github.com/MarrowMC/marrow/issues/938)).
- Added standard panel-frame padding around foreign `MarrowScreen` slot bounding boxes so EMI sidebars stay clear of modded container borders, while keeping Tom's Simple Storage Crafting Terminal, Inmis backpacks, and Farmer's Delight Cooking Pot supported.
- Gated `on_screen_mouse` on an active container or EMI overlay surface and cleared lingering search focus when a container closes, so stale sidebar or search-bar hitboxes never capture clicks or scrolls on menu or config screens.

## 2026-12-26 v0.0.1

### Highlights

- **Full EMI 1.1.24 Port (89/89 Parity)**: Browse every item, fluid, tag, and recipe in standalone Minecraft `26.4.1` with four configurable sidebars, syntax-highlighted search, double-click inventory highlighting, and 14 locales.
- **Live Creative Ordering and Component Previews**: View items in live `CreativeModeTabs` order with component variants (potions, enchanted books, goat horns, paintings, ominous bottles, and modded stacks), plus live previews and vanilla tooltips for armor trims, dyed items, firework stars, and banner patterns.
- **Interactive Recipe Tree and Zero-Dupe Filling**: Plan multi-step crafts in `BoMScreen` (including zoomed icons past `16x16` in standalone `/emi view tree`) and fill 2x2, 3x3, cooking, smithing, anvil, brewing, and stonecutter menus (with exact output button selection) with zero duplication.
- **Status-Effect Relocation, Recipe Book Toggle, and PNG Export**: Move or hide vanilla inventory status effects (`ui.effect-location`), repurpose the green recipe book button (`ui.recipe-book-action`), and save clean recipe-card PNGs to `exports/emi/recipes/` with the optional camera button.

### Sidebars, Search & Inventory Integration

#### Improvements

- Added all four configurable sidebars (`Left`, `Right`, `Top`, `Bottom`) with `Index`, `Craftables`, `Favorites`, `Lookup History`, `Craft History`, `Chess`, and `Empty` pages, stacked subpanels, three pixel-art themes, margins, 9-way alignment, and zero-allocation exclusion trimming.
- Added live `CreativeModeTabs` ordering and component-bearing variant indexing (potions, enchanted books, tipped arrows, suspicious stews, firework rockets, ominous bottles, goat horn instruments, painting variants, and modded variants) via `Ui.creative_tab_stacks`, with `Creative`, `Registered`, and `Creative + Registered` modes.
- Added `ui.effect-location` (`Top`, `Left Compressed`, `Right Compressed`, `Left`, `Right`, `Hidden`) using `HUD_SUPPRESS_INVENTORY_EFFECTS` and vanilla `mob_effect` sprites, with hover tooltips and sidebar exclusion bounds.
- Added `ui.recipe-book-action` (`Default`, `Toggle Craftables`, `Toggle Visibility`) via `SCREEN_EVENT_RECIPE_BOOK_TOGGLE`, plus exact `RecipeBookComponent` and `EffectsInInventory` visibility flags and exclusion rects.
- Added syntax-highlighted search (`@mod`, `#tag`, `$tooltip`, `%alias`, quoted phrases, linear-time Thompson NFA `/regex/`, `-` negation, `|` OR, `&` AND, grouping) and double-click inventory highlight mode.

### Recipes, Previews & Screenshots

#### Improvements

- Added `RecipeScreen` across all 17 vanilla categories plus modded `MRC2` and `marrow_recipe` categories (including `marrow:custom_crafting` shaped recipes and all 292 live `26.4.1` brewing recipes), fused category tabs, workstation strips, and back/forward navigation.
- Added live server-synced `WorldRead.item_craft_props` (`COOKING_FUEL` with speed multiplier, `COMPOSTABLE`, `REPAIRABLE`, and `Item.getCraftingRemainder()`) and `WorldRead.enchantment_check` verification via `EMID` v1.
- Added live client-side `DataComponentPatch` SNBT previews via `Ui.component_intern_snbt_client` for smithing armor trims, dyed items, cauldron washing, colored firework stars, and banner pattern duplication, including vanilla hover tooltips.
- Added the per-recipe screenshot camera button (`ui.recipe-screenshot-button` and `ui.recipe-screenshot-scale`) using `POST_GUI` cropped readback, compressed PNG encoding, and sandboxed `Files.write_export` under `exports/emi/recipes/`, plus client-local `/emi export <path>` for exporting saved favorites and tree data.

### Recipe Tree & Recipe Filling

#### Improvements

- Added the interactive 2D `BoMScreen` (Bill of Materials) with pan and zoom, `UI_ITEM_FLAG_EXACT_SIZE` scaling past `16x16` in both container overlays and standalone `MarrowScreen` views, batch multipliers, fold/expand, tag and alternate-recipe resolution, `Craft` mode inventory subtraction, leftovers, and bounded cycle detection.
- Added zero-dupe `MenuWrite.menu_click` recipe filling for 2x2 inventory, crafting table, crafter, furnace, blast furnace, smoker, stonecutter, smithing table, anvil, and brewing stand, plus `marrow:recipe_transfer` for Tom's Simple Storage `Crafting Terminal`.
- Added exact `StonecutterMenu` output selection via `Ui.menu_selectable_recipes` and `MenuWrite.menu_button`, including deferred `Ctrl+Click` craft-to-inventory.

### Config, Commands, API & Attribution

#### Improvements

- Added searchable, collapsible `ConfigScreen`, all 7 upstream presets, 26 rebindable `EmiBind`s, 13 `TBL_KEYBIND`s, `/emi` Brigadier commands, server-gated Cheat Mode, `emi.api.v1` cross-mod service calls, `include_c_tags: true` (320 `c:*` tags), and all 14 upstream locales.
- Preserved upstream MIT attribution in `LICENSE-UPSTREAM` and `THIRD_PARTY_NOTICES.md`. Thanks to Emi (`emilyploszaj`) and all upstream EMI contributors.
