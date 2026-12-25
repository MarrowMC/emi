# Third-Party Notices and Attribution

`MarrowMC/emi` is an **unofficial Marrow port** of **EMI** written clean-room in Blood for standalone Marrow on unmodified vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Emi (`emilyploszaj`) or the upstream EMI contributors.

## Upstream Source

- **Project:** EMI (`emilyploszaj/emi`)
- **Repository:** https://github.com/emilyploszaj/emi
- **Pinned branch / release:** `1.21` (base release tag `1.1.24+1.21.1` at `322171ee1d85cb1809bb7afd23d432b685756247`, plus 13 commits to `1.21` HEAD `bb8caa4c6fc113df70a53717fd520c09786d2234`)
- **License:** MIT (`Copyright (c) 2022 Emi`)
- **Upstream `LICENSE` git blob SHA:** `61ebf791c83fd2208f9201c363687ac9a0f9fa34` (preserved verbatim in `LICENSE-UPSTREAM`)
- **Authors:** Emi (`emilyploszaj`) and upstream EMI contributors (including translation contributors across all 14 locales)

## Included Upstream Assets (MIT)

- `assets/emi/icon.png` (from `xplat/src/main/resources/icon.png`)
- `assets/emi/textures/gui/{buttons,config,dash,grid,microfont,pieces}.png` (original EMI GUI pixel art)
- `assets/emi/aliases/emi.json`
- `assets/emi/category/properties/emi.json`
- `assets/emi/recipe/defaults/emi.json`
- `assets/emi/tag/exclusions/emi.json`
- `assets/emi/lang/*.json` (14 locales: `de_de`, `en_us`, `es_ar`, `es_es`, `fi_fi`, `fr_fr`, `ja_jp`, `ko_kr`, `pl_pl`, `pt_br`, `ru_ru`, `tr_tr`, `zh_cn`, `zh_tw`; two `U+2014` characters in `ru_ru.json` normalized to ASCII `-`)

## Excluded Upstream Files

- `xplat/src/main/java/dev/emi/emi/com/unascribed/qdcss/QDCSS.java`: vendored CSS-like parser without a separate license header. Excluded completely; this port uses a clean-room Blood configuration codec backed by `marrow.Save`.
- `xplat/src/main/resources/assets/emi/textures/gui/background.png` and `widgets.png`: excluded to avoid bundling vanilla-derived slot/arrow/flame/panel pixels. All 9-slice stone panels, recessed slots, arrows, flames, and sidebar icons are drawn natively in Blood via `marrow.Ui`.
- `xplat/src/main/resources/assets/fabric/**`, `fabric/**`, `forge/**`, `neoforge/**`, `dev/emi/emi/jemi/**`, `dev/emi/emi/mixin/**`, `dev/emi/emi/mixinsupport/**`: excluded because Marrow is a standalone mod loader with zero Fabric, Forge, NeoForge, JEI, or Mixin dependencies.
- `xplat/src/main/resources/assets/{c,minecraft}/models/tag/**` and `assets/emi/models/item/{half,quarter,third}_item.json`: excluded (not used by Marrow's native tag-cycling slot renderer).
