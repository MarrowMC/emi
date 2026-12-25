# EMI (Unofficial Marrow Port)

An **unofficial Marrow port** of [EMI](https://github.com/emilyploszaj/emi) (`1.1.24`, MIT) written clean-room in Blood for standalone [Marrow](https://marrowmc.com) on unmodified vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with Emi (`emilyploszaj`) or the upstream EMI contributors. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md` for full attribution.

## Status

**`v0.0.1` (89/89 applicable parity rows complete, 4 N/A for standalone Marrow; see `PARITY.md`).** Built on Marrow `0.3.9` post-release `22ea7d81` (`SDK_SCHEMA_HASH = 0xCFFF218DBBE7C501`, targeting Marrow `v0.3.10+`), Blood `0.0.22`, and unmodified vanilla Minecraft `26.4.1`.

## Features

- **Four configurable sidebars** (`Left`, `Right`, `Top`, `Bottom`): `Index` (live `CreativeModeTabs` display order with component-bearing variants via `Ui.creative_tab_stacks`), `Craftables`, `Favorites`, `Lookup History`, `Craft History`, `Chess` (playable 8x8 with 2-ply alpha-beta AI and PvP packets), and `Empty`. Supports stacked subpanels, `Transparent`/`Vanilla`/`Modern` themes, `Visible`/`Invisible` headers, margins, 9-way alignment, and zero-allocation exclusion-area trimming.
- **Status-effect relocation & recipe book integration:** Supports all 6 `ui.effect-location` modes (`Top`, `Left Compressed`, `Right Compressed`, `Left`, `Right`, `Hidden`) using `HUD_SUPPRESS_INVENTORY_EFFECTS` and vanilla `mob_effect` sprites, and all 3 `ui.recipe-book-action` modes (`Default`, `Toggle Craftables`, `Toggle Visibility`) via `SCREEN_EVENT_RECIPE_BOOK_TOGGLE` with exact `RecipeBookComponent` and `EffectsInInventory` exclusions.
- **Syntax-highlighted search engine:** Plain text (name, path, aliases), `@mod`, `#tag` (320 built-in `c:*` tags enabled via `include_c_tags: true`), `$tooltip`, `%alias`, `"exact phrase"`, `/regex/` (linear-time, ReDoS-safe Thompson NFA), `-` negation, `|` OR, space/`&` AND, parentheses `(...)`, `Ctrl+F` focus, `RMB` clear, and **double-click inventory highlight mode** (yellow border, dims non-matching slots).
- **All 17 vanilla + modded recipe categories (`RecipeScreen`):** `Crafting` (shaped, shapeless, transmute, dye, decorated pot, firework stars, banner duplication, special recipes, and `marrow:custom_crafting` shaped display), `Smelting`, `Blasting`, `Smoking`, `Campfire Cooking`, `Stonecutting`, `Smithing` (transform + trim with live trimmed-armor previews), `Anvil Repairing` (live `REPAIRABLE`, combine, and `enchantment_check`-verified enchanted books), `Grinding`, `Brewing` (all 292 live `26.4.1` `minecraft:brewing` recipes), `World Interaction` (live `26.4.1` `block_transformer/*.json`, concrete, shearing, tall flowers, cauldron washing with dyed previews, fluid interactions, buckets, mud), `Fuel` (live `COOKING_FUEL` with speed multiplier, tag-compressed), `Composting` (live `COMPOSTABLE`, tag-compressed), `Info`, `Tag`, plus modded `marrow_recipe` / `MRC2` categories (e.g. `farmersdelight:cooking`, `farmersdelight:cutting`).
- **Recipe screenshot export:** Optional per-recipe camera button (`ui.recipe-screenshot-button`, `ui.recipe-screenshot-scale`) captures a clean `POST_GUI` recipe card (hiding buttons and tooltips on the capture frame) and writes a compressed PNG to `<gameDir>/exports/emi/recipes/` via sandboxed `Files.write_export`.
- **Interactive Recipe Tree (`BoMScreen` / Bill of Materials):** Pan & zoom 2D tree (`Ui.push_pose`/`Ui.pop_pose` in container overlays and `Ui.item_ex` `UI_ITEM_FLAG_EXACT_SIZE` in standalone `MarrowScreen` views), orthogonal pixel connectors, `xN` batch multiplier (with `ideal_batch` LCM), fold/expand, tag & alternate-recipe resolution, `Total Cost` with **inventory-subtracted `Craft` mode** (and synthetic `Favorites` steps), `Leftovers`/remainders, chanced outputs, and bounded cycle detection (`MAX_BOM_DEPTH = 16`, `MAX_BOM_NODES = 256`).
- **Zero-dupe Recipe Fill & Quick-Craft:** Real server-validated `MenuWrite.menu_click` planner for `InventoryMenu` (2x2), `CraftingMenu` (3x3), `CrafterMenu`, `Furnace`/`BlastFurnace`/`Smoker`, `Stonecutter` (input fill + exact `Ui.menu_selectable_recipes` / `MenuWrite.menu_button` output selection), `Smithing`, `Anvil`, and `BrewingStand`, plus `marrow:recipe_transfer` for Tom's Simple Storage `Crafting Terminal`. Hovering `+` highlights missing ingredients in red.
- **Strictly gated Cheat Mode:** `Ctrl+LMB`/`Ctrl+RMB`/`Ctrl+MMB` and cursor deletion are enforced both client-side and server-side (`player_perm_level >= 2 || game_mode == CREATIVE`), rate-limited, with a strict `DataComponentPatch` SNBT allowlist. Zero item spawning in Survival non-op.
- **Config, Presets, Commands & API:** Searchable collapsible `ConfigScreen` (`OPEN_CONFIG`, 11 groups, `config.png` jump rail, live multi-key/mouse `EmiBind` capture, reload button), all 7 upstream `ConfigPresets`, `/emi` Brigadier commands (`config`, `export`, `reload`, `view recipe`, `view tree`, `tree goal`, `tree resolution`, `tree batch`, `give`), `emi.api.v1` `Core.service_call`, `assets/emi/**` resource-pack loaders, and all 14 upstream locales.

## Build & Test

```powershell
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <private-db-dir>
marrow fuse . -o emi.clot --compile --release --sdk <marrow-sdk-dir> --db <private-fuse-db>
marrow fuzz --clot emi.clot --dll <marrow.dll> --seed 0x6D6172726F77 --runs 200 --steps 100 --fault-rate 0.05 --timeout-sec 300 --out-dir <fuzz-dir> --json
```

## License

MIT. See `LICENSE` and `LICENSE-UPSTREAM`.
