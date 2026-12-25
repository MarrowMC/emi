# EMI (Unofficial Marrow Port)

An **unofficial Marrow port** of [EMI](https://github.com/emilyploszaj/emi) (`1.1.24`, MIT) written clean-room in Blood for standalone [Marrow](https://marrowmc.com) on unmodified vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with Emi (`emilyploszaj`) or the upstream EMI contributors. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md` for full attribution.

## Status

Currently **untagged / blocked on Marrow core primitives** for the final 100% parity gate (see `PARITY.md`). All unblocked features are implemented, unit-tested (`13/13`), and verified live on Minecraft `26.4.1` (standalone `1280x720`, ultrawide `3440x1440`, Survival `cheats=false` anti-cheat, and 5-mod co-load with Farmer's Delight, Tom's Simple Storage, Inmis, and ClientSort).

## Features

- **Four configurable sidebars** (`Left`, `Right`, `Top`, `Bottom`): `Index`, `Craftables`, `Favorites`, `Lookup History`, `Craft History`, `Chess` (playable 8x8 with 2-ply alpha-beta AI and PvP packets), and `Empty`. Supports stacked subpanels, `Transparent`/`Vanilla`/`Modern` themes, `Visible`/`Invisible` headers, margins, 9-way alignment, and zero-allocation exclusion-area trimming.
- **Syntax-highlighted search engine:** Plain text (name, path, aliases), `@mod`, `#tag`, `$tooltip`, `%alias`, `"exact phrase"`, `/regex/` (linear-time, ReDoS-safe Thompson NFA), `-` negation, `|` OR, space/`&` AND, parentheses `(...)`, `Ctrl+F` focus, `RMB` clear, and **double-click inventory highlight mode** (yellow border, dims non-matching slots).
- **All 17 vanilla + modded recipe categories (`RecipeScreen`):** `Crafting` (shaped, shapeless, transmute, dye, decorated pot, special recipes, and `marrow:custom_crafting` shaped display), `Smelting`, `Blasting`, `Smoking`, `Campfire Cooking`, `Stonecutting`, `Smithing` (transform + trim), `Anvil Repairing` (material, combine, enchanted books), `Grinding`, `Brewing` (all 292 live `26.4.1` `minecraft:brewing` recipes with tinted potions), `World Interaction` (live `26.4.1` `block_transformer/*.json` stripping/scraping/unwaxing/tilling/pathing/waxing, concrete, shearing, tall flowers, cauldron washing, fluid interactions, buckets, mud), `Fuel` (tag-compressed), `Composting` (tag-compressed), `Info`, `Tag`, plus modded `marrow_recipe` / `MRC2` categories (e.g. `farmersdelight:cooking`, `farmersdelight:cutting`).
- **Interactive Recipe Tree (`BoMScreen` / Bill of Materials):** Pan & zoom 2D tree (`Ui.push_pose`/`Ui.pop_pose` + `Ui.item_ex`), orthogonal pixel connectors, `xN` batch multiplier (with `ideal_batch` LCM), fold/expand, tag & alternate-recipe resolution, `Total Cost` with **inventory-subtracted `Craft` mode** (and synthetic `Favorites` steps), `Leftovers`/remainders, chanced outputs, and bounded cycle detection (`MAX_BOM_DEPTH = 16`, `MAX_BOM_NODES = 256`).
- **Zero-dupe Recipe Fill & Quick-Craft:** Real server-validated `MenuWrite.menu_click` planner for `InventoryMenu` (2x2), `CraftingMenu` (3x3), `CrafterMenu`, `Furnace`/`BlastFurnace`/`Smoker`, `Stonecutter` (input fill), `Smithing`, `Anvil`, and `BrewingStand`, plus `marrow:recipe_transfer` for Tom's Simple Storage `Crafting Terminal`. Hovering `+` highlights missing ingredients in red.
- **Strictly gated Cheat Mode:** `Ctrl+LMB`/`Ctrl+RMB`/`Ctrl+MMB` and cursor deletion are enforced both client-side and server-side (`player_perm_level >= 2 || game_mode == CREATIVE`), rate-limited, with a strict `DataComponentPatch` SNBT allowlist. Zero item spawning in Survival non-op.
- **Config, Presets, Commands & API:** Searchable collapsible `ConfigScreen` (`OPEN_CONFIG`, 11 groups, `config.png` jump rail, live multi-key/mouse `EmiBind` capture, reload button), all 7 upstream `ConfigPresets`, `/emi` Brigadier commands (`config`, `reload`, `view recipe`, `view tree`, `tree goal`, `tree resolution`, `tree batch`, `give`), `emi.api.v1` `Core.service_call`, `assets/emi/**` resource-pack loaders, and all 14 upstream locales.

## Build & Test

```powershell
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <private-db-dir>
marrow fuse --compile . -o emi.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <private-fuse-db> --release --include-c-tags
```

## License

MIT. See `LICENSE` and `LICENSE-UPSTREAM`.
