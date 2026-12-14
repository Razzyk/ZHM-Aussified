# ZHM Aussified

A submod for the Hearts of Iron IV mod **ZHM** that replaces ZHM's **Italy**, **France**, **United Kingdom**, and **South Africa** national focus trees with the focus trees from **AMSB (An Australian Make Shift Bridges)**, rebalanced and adapted for ZHM (`1.20.*`).

## Requirements

- **ZHM** (Hearts of Iron IV `1.20.*`)
- Enable both **ZHM** and **ZHM Aussified** in your Paradox Launcher playset (`descriptor.mod` declares `dependencies = { "ZHM" }` so load order is handled automatically).

## What's Included

- **Overwritten Focus Trees**: `italy.txt`, `france.txt`, `uk.txt`, and `south_africa.txt` from AMSB.
- **Ported Spirits, GFX & Localization**: All custom ideas, 41 ported focus/poster icons with shine definitions, and English localization (`localisation/english/zhm_aussified_l_english.yml`).
- **UK Propaganda Posters**: AMSB's British propaganda campaign system scoped strictly to `ENG`.
- **Non-Invasive ZHM Integration**: Uses additive `on_startup` and `on_capitulation` hooks (`common/on_actions/zhm_aussified_on_actions.txt`) rather than overwriting ZHM's `history/countries` files, preserving ZHM 1.20 doctrines, techs, OOBs, and compatibility with companion submods like `ZHM No Asia`.

## Compatibility & Balance Adjustments for ZHM

Since ZHM keeps Germany, USSR, USA, Japan, and the other dominions/Axis minors at ZHM baseline values, the four AMSB trees have been adapted and tuned to stay balanced in ZHM:

### Italy
- Restored ZHM's `ITA_regia_aeronautica_dynamic_modifier` air upgrades, `ITA_military_industry_dynamic_modifier` upgrades, and `italy_alt_hist` game rule checks.
- `ITA_strengthen_northern_industry`: `8 civ / 8 mil` → `4 civ / 4 mil`.
- `ITA_modernize_the_mezzogiorno`: `3 civ / 3 mil / 6 dock` → `3 civ / 3 mil / 3 dock`.
- `ITA_naval_power_projection`: `6 dock` → `4 dock`.

### France
- Removed/adapted `EFR` (Vichy) tag references for ZHM compatibility and ensured `FPM_disjointed_government1` / `FPM_disjointed_government` are cleanly removed by `FRA_defensive_strategems` and upon capitulation.
- Kept ZHM's 3 starting research slots.
- `FPM_disjointed_government1` / `FPM_disjointed_government` surrender limit: `-15% / -10%` → `-35% / -20%`.
- Pre-cap pacing & factories: `FRA_conseil_national_economique`, `FRA_industrial_expansion`, and `FRA_colonial_industry` set to `cost = 10`; `FRA_begin_rearmament` `8` → `4` mils; `FRA_dirigisme` `4` → `2` mils; toned down pre-cap military/industrial spirits.
- Post-cap Free France: `FRA_rally_defectors` spawned divisions `12` → `6` and offsite civs `8` → `5`; `FRA_appeal_to_overseas_territories` offsite civs `8` → `5`; `FRA_the_free_french_navy` offsite dockyards `5` → `3`; `FRA_eco_post_cap_idea` (30d) output `+1500%` → `+300%`; `FRA_cef` vs. Italy `+10%/+10%` → `+5%/+5%`; `FRA_expand_intelligence_idea` operative slots `3` → `1`.

### United Kingdom
- Fixed `ENG_devaluated_pound` (`original_tag = ENG`), `ENG_raf_idea` icon, and `ENG_air_production_prop` idea reference.
- `ENG_state_of_the_economy` 1→5 chain smoothed from `-8% const / +12% CG / -8% output` up to `+5% const / +5% output / +3% max eff / +25% building slots`.
- Toned down `ENG_raf_idea`, `motorized_army` 1→3, `ENG_home_army_idea`, `Increased_enlistment`, `ENG_devaluated_pound`, `GBR_british_mobilisation_support`, and SOE operative slots.
- Adjusted costs: Dominion development focuses `2` → `5`; fortification focuses `1` → `3`; `uk_extra_tech_slot` & `naval_rearmament_focus` `5` → `10`.
- UK Propaganda Posters raised from `25` → `50 PP` with scaled-down modifiers.

### South Africa
- Defined `CZE_fortification_focus` for `SAF_Defense_of_Africa`.
- Kept ZHM's starting SAF industry and core shared spirits (`SAF_cheap_labor_1..3`, `SAF_gold_exports`, `SAF_history_of_segregation`, `SAF_ossewabrandwag`) with `SAF_cheap_labor_4` scaled to match.
- Toned down `SAF_civilian_complex_expansion`, `SAF_military_complex_expansion`, `saf_expand_inf_production`, `SAF_operation_husky`, `SAF_operation_overlord`, and `SAF_field_marshall_jan_smuts` (`100` → `50` army XP).
- Raised factory/dockyard focuses to `cost = 10` and key military production/operation spirit focuses to `cost = 7`.
