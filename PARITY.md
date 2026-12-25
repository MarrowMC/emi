# EMI Parity Manifest (`emilyploszaj/emi` `1.1.24` / `bb8caa4c`)

- **Upstream repo:** https://github.com/emilyploszaj/emi (MIT, `Copyright (c) 2022 Emi`, `LICENSE` blob `61ebf791c83fd2208f9201c363687ac9a0f9fa34`)
- **Pinned release / commit:** `1.1.24+1.21.1` (`322171ee1d85cb1809bb7afd23d432b685756247`) + 13 commits to `1.21` HEAD (`bb8caa4c6fc113df70a53717fd520c09786d2234`)
- **Target:** Standalone Marrow (`sdk: "^0.3.9"`), Blood `0.0.23`, unmodified vanilla Minecraft `26.4.1`
- **Verified snapshot:** `snap-22ea7d81` (`marrow 0.3.9` post-release, `SDK_SCHEMA_HASH = 0xCFFF218DBBE7C501`)
- **Release gate:** `READY` (`89/89` applicable rows done, `0` blocked, `4` N/A)

## Summary

| Surface | Done | Blocked | N/A (standalone) |
| --- | ---: | ---: | ---: |
| Sidebars & Chrome | 12 | 0 | 0 |
| Search & Data Loaders | 13 | 0 | 0 |
| Recipe Categories & `RecipeScreen` | 23 | 0 | 0 |
| `BoMScreen` (Recipe Tree) | 11 | 0 | 0 |
| Recipe Fill & Quick-Craft | 10 | 0 | 0 |
| Favorites, History & Chess | 6 | 0 | 0 |
| Keybinds, Config, Presets, Commands & API | 9 | 0 | 2 |
| Assets, Locales & License | 5 | 0 | 2 |
| **Total** | **89** | **0** | **4** |

## 1. Sidebars & Chrome

| ID | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| SB-01 | 4 configurable sidebars (`Left`, `Right`, `Top`, `Bottom`) | done | `ui_sidebars.blood` |
| SB-02 | Page types: `Index`, `Craftables`, `Favorites`, `LookupHistory`, `CraftHistory`, `Empty`, `Chess` | done | All 7 active types + `None` |
| SB-03 | Stacked subpanels (`SidebarSubpanels`, configurable rows) | done | Docked beneath primary grid |
| SB-04 | Themes: `Transparent`, `Vanilla` (`#C6C6C6` stone), `Modern` (dark deepslate) | done | Native pixel bevels |
| SB-05 | Headers: `Visible` / `Invisible`, `< 1/N >` arrows, cycle-type button, scroll paging | done | Uses `buttons.png` 16x16 arrows |
| SB-06 | Size (`max_cols`, `max_rows`), 4-sided `Margins`, 9-way `ScreenAlign` | done | Zero-alloc `compute_chrome_layout` |
| SB-07 | Exclusion areas (container, creative tabs, `Ui.exclusions`, `emi.api.v1`, `RecipeScreen` tabs/workstations, active effects) | done | Cached across `HUD_PHASE_CONTAINER_WIDGETS` & `HOOK_HUD_2D` |
| SB-08 | Bottom-left `EMI` config button (20x20, `Shift+Click` cheat toggle, red active dot) & `Tree` button (`Auto`/`Shown`/`Hidden`) | done | Uses `buttons.png` |
| SB-09 | `DisabledToast` on `Ctrl+O` hide | done | `draw_disabled_toast` |
| SB-10 | `ui.center-search-bar` (centered vs docked under right sidebar) | done | `compute_chrome_layout` |
| SB-11 | `ui.effect-location` (`TOP`, `LEFT`, `LEFT_COMPRESSED`, `RIGHT_COMPRESSED`, `RIGHT`, `HIDDEN`) | done | `HUD_SUPPRESS_INVENTORY_EFFECTS` + `ui_effects.blood` (`<ns>:mob_effect/<path>` sprites, hover tooltips, zero-alloc layout & exclusion) |
| SB-12 | `ui.recipe-book-action` (`DEFAULT`, `TOGGLE_CRAFTABLES`, `TOGGLE_VISIBILITY`) + exact `RecipeBookComponent` open/bounds | done | `SCREEN_EVENT_RECIPE_BOOK_TOGGLE` intercept + `MENU_SCREEN_FLAG_RECIPE_BOOK_OPEN` / `EFFECTS_VISIBLE` + `MMX1` `Ui.exclusions` |

## 2. Search & Data Loaders

| ID | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| SR-01 | Plain-text search (name, path, aliases; optional tooltip/mod/tags) | done | `search.blood`, `@budget(max_heap_allocs: 0)` |
| SR-02 | `@mod` (namespace + `Core.mod_name_for_namespace`) | done | Blue `#5555FF` span |
| SR-03 | `#tag` (item & fluid tags, including 320 `c:*` tags) | done | Green `#55FF55` span |
| SR-04 | `$tooltip` (lazy incremental `Ui.item_tooltip_lines` + subtype subtitles) | done | Yellow `#FFFF55` span |
| SR-05 | `%alias` / creative-tab prefix | done | Orange `#FFAA55` span |
| SR-06 | `"exact phrase"` quoted queries | done | Backslash escapes supported |
| SR-07 | `/regex/` queries (case-insensitive, ReDoS-safe) | done | `regex.blood` Thompson NFA, 256-state bitset, `O(N*M)` |
| SR-08 | `-` negation, `\|` OR, space/`&` AND, `(...)` grouping | done | Shunting-yard RPN |
| SR-09 | Syntax highlighting in search bar (`Ui.text_edit_set_spans`) | done | Verified live in `02`, `04`, `12`, `25`, `29` |
| SR-10 | Double-click inventory highlight mode (yellow border, dims non-matching slots) | done | Verified live in `03_search_highlight_720p.png` |
| SR-11 | `Ctrl+F` focus, `RMB` clear, `E`/`1-9` isolation, persisted search, `searchSidebarFocus`/`emptySearchSidebarFocus` | done | `lib.blood` |
| SR-12 | `assets/emi/{aliases,category/properties,index/stacks,recipe/defaults,recipe/filters,recipe/additions,tag/exclusions}/*.json` | done | `Data.list_data_resources(DATA_DOMAIN_CLIENT)` + bundled `ASSET_VFS` (note `F3+T` invalidation tracked in `GAP-FL-03`) |
| SR-13 | `c:hidden_from_recipe_viewers` + edit-mode `hideStack` / `hideStackById` | done | Persisted in `EmiPersistentData` |

## 3. Recipe Categories & `RecipeScreen`

| ID | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| RC-01 | `minecraft:crafting` (shaped, shapeless, 2x2/3x3, `marrow:custom_crafting` `#656`) | done | 1,445 recipes standalone; verified `inmis:bejeweled_backpack` |
| RC-02 | Special crafting: transmute (33: bundles/shulkers), dye (6), decorated pot, banner duplicate (16), book cloning, map extending, firework rocket (1..3), firework star & fade, shield decoration (16), tipped arrows, suspicious stew (16), tool repair | done | `recipes_loader.blood` |
| RC-03 | `minecraft:smelting` (73), `blasting` (25), `smoking` (9), `campfire_cooking` (9) | done | Animated flame + filling arrow + XP + seconds |
| RC-04 | `minecraft:stonecutting` (382) | done | `ui_recipe.blood` |
| RC-05 | `minecraft:smithing` transform (12) + trim (18) | done | Live `minecraft:trim` output icon & vanilla tooltip via `Ui.component_intern_snbt_client` |
| RC-06 | `emi:anvil_repairing` (material repair incl. copper/spear/mace/wolf armor, combine, enchanted book) | done | Live `data/*/enchantment/*.json` |
| RC-07 | `emi:grinding` (tool repair + book disenchanting) | done | `recipes_loader.blood` |
| RC-08 | `minecraft:brewing` (all 292 live `26.4.1` JSON recipes) | done | Real tinted potions via `resolveSubtypeIcon` |
| RC-09 | `emi:world_interaction` (live `26.4.1` `block_transformer/*.json` axe/hoe/shovel/honeycomb + 16 concrete, shearing, tall flowers, cauldron washing, cobble/stone/obsidian/basalt, bucket fill, water bottle, mud) | done | 55 pages live |
| RC-10 | `emi:fuel` (tag-compressed, live `COOKING_FUEL` + speed multiplier) | done | Synced live via `WorldRead.item_craft_props` (`EMID_REC_CRAFT_PROPS`) |
| RC-11 | `emi:composting` (tag-compressed, live `COMPOSTABLE` bps) | done | Synced live via `WorldRead.item_craft_props` (`EMID_REC_CRAFT_PROPS`) |
| RC-12 | `emi:info` (from `recipe/additions` and `emi.api.v1`) | done | `ui_recipe.blood` |
| RC-13 | `emi:tag` (457 non-excluded item/fluid tags, paginated member grid) | done | Also serves as BoM tag-resolution picker |
| RC-14 | `emi:ingredient` & `emi:resolution` | done | Integrated with `TagView` + `resolve_tag` |
| RC-15 | Modded `MRC2` & `data/*/marrow_recipe/*.json` (`farmersdelight:cooking` 28, `cutting` 105, generic) | done | Verified live in `03_coload_720p` |
| RC-16 | Fused category tabs + tab-page `< >` + category `< >` + recipe page `< 1/N >` | done | Classic `#C6C6C6` beveled stone |
| RC-17 | Workstation strip (`Bottom`, `Left`, `Right`, `None`), clickable for category recipes | done | `ui_recipe.blood` |
| RC-18 | Back/forward history (`Backspace`, mouse 4/5, back button) | done | Bounded `MAX_NAV_HISTORY = 64` |
| RC-19 | Ingredient cycling (1s), tag/catalyst/remainder/chance corner badges, `show-cost-per-batch`, `show-recipe-ids` | done | `draw.blood` |
| RC-20 | Per-recipe `+` Fill, `Tree`, `Default` heart buttons (omits Tree/Default on 0-output recipes per `#1286`) | done | Uses `buttons.png` |
| RC-21 | Live `CreativeModeTabs` ordered component-bearing index (`index-source = CREATIVE`) + client-side `trim`/`dyed_color`/`firework_explosion`/`banner_patterns`/`ominous_bottle`/`instrument`/`painting` icon previews | done | `Ui.creative_tab_stacks(0, ...)` (filtering `minecraft:op_blocks` in `Creative`) + `Ui.component_intern_snbt_client` + packed `ItemView.key` & `Ui.item_tooltip_lines` |
| RC-22 | Live `DataComponents.{COOKING_FUEL,COMPOSTABLE,REPAIRABLE}` & `Item.getCraftingRemainder()` & `Enchantment.canEnchant` queries | done | Server `WorldRead.item_craft_props` synced via `EMID_FLAG_LIVE_PROPS` + `WorldRead.enchantment_check` (offline baseline retained for pre-sync/unit tests) |
| RC-23 | `EmiScreenshotRecorder` (`ui.recipe-screenshot-button`, `ui.recipe-screenshot-scale`) | done | `Gpu.capture_world_request_rect(CAPTURE_STAGE_POST_GUI, ..., CAPTURE_FLAG_RECT_GUI_SPACE)` + `image.encode_png_rgba8_compressed` + sandboxed `Files.write_export` (`exports/emi/recipes/`) |

## 4. `BoMScreen` (Recipe Tree / Bill of Materials)

| ID | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| BM-01 | Interactive 2D node-and-edge tree with orthogonal pixel connectors | done | `bom.blood`, `ui_bom.blood` |
| BM-02 | Pan (drag) & zoom (scroll + `-`/`100%`/`+`, `0.5x..2.0x`) | done | Native `Ui.push_pose`/`pop_pose` in `HUD_PHASE_CONTAINER_WIDGETS` |
| BM-03 | `Total Cost` (flat + chanced + catalysts) | done | `bom_solve_costs` |
| BM-04 | `Craft` vs `View` mode (inventory subtraction, `ok`/partial/missing coloring, `Craftable` state) | done | Verified live in `14_bom_piston_x4_craft_zoom_720p.png` |
| BM-05 | `Leftovers` / remainders (excess batch output + `milk_bucket`/`water_bucket` -> `bucket`) | done | Verified live on Cake & FD Cooking Pot |
| BM-06 | Batch multiplier (`-`/`+`/scroll, `Shift` `x16`, `Ctrl` `x64`, `LMB` `ideal_batch` LCM) | done | Bounded `1..=1_000_000` |
| BM-07 | Fold/expand node, resolve tag (`#planks` -> `oak`/`birch`), switch alternate sub-recipe | done | `LMB` / `Shift+LMB` |
| BM-08 | Cycle detection & bounded depth/nodes (`16` / `256`) | done | Verified live on `iron_block <-> iron_ingot` |
| BM-09 | Synthetic Craft-mode `Favorites` + default/resolution/goal persistence | done | Verified live in `15` & `20` |
| BM-10 | Zero-alloc `bom_layout_into` + `?` Help tooltip | done | `@budget(max_heap_allocs: 0)` |
| BM-11 | `> 16x16` zoomed-in item icons (`UI_ITEM_FLAG_EXACT_SIZE`) & tint in standalone `MarrowScreen` (`HOOK_HUD_2D`) | done | `Ui.item_ex` with `UI_ITEM_FLAG_EXACT_SIZE` and scaled coordinates in `HOOK_HUD_2D` (Marrow `#771`) |

## 5. Recipe Fill & Quick-Craft

| ID | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| RF-01 | `InventoryMenu` (2x2, `too_small` check for 3x3) | done | `filler.blood` |
| RF-02 | `CraftingMenu` (3x3) & `CrafterMenu` (3x3) | done | Verified live Survival `Shift+Click` batch craft (exact conservation) |
| RF-03 | `FurnaceMenu`, `BlastFurnaceMenu`, `SmokerMenu` | done | `filler.blood` |
| RF-04 | `SmithingMenu`, `AnvilMenu`, `BrewingStandMenu` | done | `filler.blood` |
| RF-05 | `StonecutterMenu` input fill | done | `filler.blood` |
| RF-06 | `StonecutterMenu` exact recipe button selection (`MenuWrite.menu_button`) | done | `Ui.menu_selectable_recipes` + zero-alloc `find_selectable_recipe_button` + `MenuWrite.menu_button` + deferred `Ctrl+Click` take |
| RF-07 | Tom's Simple Storage `Crafting Terminal` (`marrow:recipe_transfer`) | done | Sends `net.JeiTransferC2sV2` |
| RF-08 | `Shift+Click` max batch, `Ctrl+Click` craft-to-inventory, craft-to-cursor, `Craftables` 1-click | done | Deferred result-slot take avoids client/server race |
| RF-09 | Missing-ingredient red slot preview on `+` hover | done | `FillCheck.missing_mask` |
| RF-10 | Zero-dupe conservation (real `MenuWrite.menu_click`, shadow-simulated) | done | 25-seed randomized property test + live E2E |

## 6. Favorites, History & Chess

| ID | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| FH-01 | `A` to favorite/unfavorite stacks & pinned recipes (with batch count) | done | `config.blood` |
| FH-02 | Drag-reorder favorites | done | `reorder_favorite` + ghost icon |
| FH-03 | Persistence across save/quit/relaunch (`Save.cfg_set` + `Save.save_blob`) | done | Verified live in `20_relaunch_favorites_720p.png` |
| FH-04 | `Lookup History` & `Craft History` (deduplicated, bounded 128) | done | Persisted |
| FH-05 | Playable 8x8 `Chess` (legal moves, castling, en passant, promotion, check/mate/stalemate, 2-ply AI) | done | `chess.blood` + `pieces.png` |
| FH-06 | Networked `Chess` PvP (`PKT_CHESS_C2S` / `PKT_CHESS_S2C`) | done | `net_proto.blood` |

## 7. Keybinds, Config, Presets, Commands & API

| ID | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| KC-01 | All 26 `EmiBind`s (multi-key + modifier + mouse) + 13 `TBL_KEYBIND`s | done | `config.blood`, `content.blood` |
| KC-02 | Searchable, collapsible `ConfigScreen` (11 groups, `config.png` jump rail, sidebar editor, reload, `OPEN_CONFIG`) | done | `ui_config.blood` |
| KC-03 | All 7 `ConfigPresets` (`productive`, `recipe-book-plus`, `low-distraction`, `empty-search-craftable`, `author-binds`, `backup`, `defaults`) | done | `apply_preset` |
| KC-04 | Cheat mode (`True`/`False`/`Creative`), server-gated on `perm >= 2 \|\| CREATIVE`, rate-limited, SNBT allowlist | done | Verified in `SimHost` + `01` (64 diamonds) + `04` (0 diamonds) |
| KC-05 | `/emi` Brigadier commands (`view recipe`, `view tree`, `tree goal`, `tree resolution`, `tree batch`, `give`, `reload`, `config`, `export`) | done | Strict `perm_level: 2` on privileged subcommands; `config` & `export` run client-local |
| KC-06 | `HOOK_ITEM_TOOLTIP` italic blue mod name + modal tooltip suppression | done | `on_item_tooltip` |
| KC-07 | `emi.api.v1` cross-mod `Core.service_call` (14 ops: categories, workstations, recipes, info, exclusions, hide, alias, search, nav) | done | Domain-safe via `SharedState` |
| KC-08 | `EMID` v1 chunked server-to-client datapack sync (with `xxh64` checksum, `/reload` refresh) | done | Dedicated-server-safe |
| KC-09 | `MCAT` metadata (`include_c_tags: true`, `has_config_screen: true`, `has_services: true`, `provides: ["emi.api.v1"]`) | done | `marrow.blood` |
| KC-10 | `useGlobalConfig` (cross-instance `~/.config/emi/global.css`) | n/a | Intentionally scoped per-instance by Marrow's sandbox |
| KC-11 | `JEMI` (JEI plugin bridge) | n/a | Standalone Marrow; replaced by `MRC2`, `marrow_recipe`, and `emi.api.v1` |

## 8. Assets, Locales & License

| ID | Upstream Feature | Status | Notes |
| --- | --- | --- | --- |
| AL-01 | All 14 upstream locales (`de_de`, `en_us`, `es_ar`, `es_es`, `fi_fi`, `fr_fr`, `ja_jp`, `ko_kr`, `pl_pl`, `pt_br`, `ru_ru`, `tr_tr`, `zh_cn`, `zh_tw`) | done | `10,381` `MLOC2` entries |
| AL-02 | Original EMI GUI textures (`icon.png`, `buttons.png`, `config.png`, `pieces.png`, `microfont.png`, `dash.png`, `grid.png`) | done | `assets/emi/` |
| AL-03 | Bundled `aliases`, `category/properties`, `recipe/defaults`, `tag/exclusions` JSONs | done | `assets/emi/` |
| AL-04 | Native Blood 9-slice panels, slots, arrows, flames, sidebar icons (replacing `background.png`/`widgets.png`) | done | Avoids bundling vanilla-derived art |
| AL-05 | `LICENSE`, verbatim `LICENSE-UPSTREAM`, `THIRD_PARTY_NOTICES.md` | done | MIT verified |
| AL-06 | `assets/fabric/**` & loader mixins | n/a | Standalone Marrow |
| AL-07 | `QDCSS.java` | n/a | Excluded; clean-room JSON config via `marrow.Save` |
