# #333 prop placements for #335 — schema `ae-village-props-placement/1`

One file per theme × layout × population band: `<theme>_<layout>_<band>.json` (4 themes × 4 layouts × {full, low} = 32 files). `index.json` lists them.

Top level
- `layout_id`: #332 layout (`village_small`, `village_large`, `city_small`, `city_large`); `theme`: sand | forest | jungle | snow.
- `population_band`: `full` or `low`. `houses_drawn_N`: N from the #332 header (`population.full` / `population.low_25pct`). Draw temples + first N houses by `order`, then these props.
- `look`: `timber` for villages, `stone` for cities (Michael: timber in villages, stone in cities). `vessels` and `crates` are shared neutral-look pieces.
- `k_house`: #332 house scale; village GLB units = kit metres × k_house.
- `keep_courtyard`: clear-centre radius, garden outer radius and platform radius (kit metres).
- `old_10m_pieces`: the old 10 m pieces placed in this file. Only in `low` village files; never in `full`, never in cities.

Each entry in `props`
- `id`: unique instance id.
- `prop`: prop id, e.g. `well_timber`, `courtyard_small_stone`, `market_timber` (old 10 m market), `courtyard_timber` (old 10 m courtyard).
- `lod0`, `lod1`: LOD file names (paths assume the kit lands under `models/village_props/<theme>/`; adjust the prefix to the published layout).
- `position_kit_m`: [x, 0, z] in kit metres. `position_village_glb`: same point in #332 village GLB space.
- `rotationY_rad`: rotation about +Y, radians, same convention as #332 `rotY`.
- `scale`: 1.0 (props are authored in kit metres).
- `zone`: `keep_courtyard_edge` | `house_rings` | `low_population_outer_rings`.
- `footprint_kit_m`: bounding x × z size per LOD, for collision checks.

Population between low and full: the `house_rings` and `keep_courtyard_edge` props were checked against full population, and houses only disappear as N drops, so the `full` file stays collision-free for any N. The old 10 m pieces were checked only with the low-band houses (outer rings empty); drop them once population rises above the low band.

## Revision after QA #333 fix 4 (placement fix)
- `keep_courtyard.clear_centre_radius_m` is now the **padded** radius: garden outer edge + 0.3 m + 0.1 m pad. Props must be fully outside this padded radius, so they stay outside the nominal radius (garden outer edge + 0.3 m) even after 1 cm position rounding.
  - village_small 23.92 m, village_large 24.36 m, city_small 26.37 m, city_large 29.32 m.
- `keep_courtyard.clear_centre_radius_nominal_m`: the unpadded radius (garden outer edge + 0.3 m), kept for reference.
- `keep_courtyard.clear_centre_pad_m`: 0.1.
- Collision checks use each theme's own building footprints, decoded from the #332 approved GLBs, including the temple ground plinth:
  - temple x × z: sand 9.719 × 10.175 m, forest 9.872 × 10.289 m, jungle 10.992 × 11.622 m, snow 9.643 × 10.102 m.
  - houses hut/hut_b 3.78 × 3.83 m, booth/booth_b 4.14 × 3.64 m, the same in every theme.
- Prop footprints are the union of the LOD0 and LOD1 bounds, including off-centre bounds.
- `lod0`/`lod1` paths are unchanged (`models/village_props/<theme>/...`). The fix 4 kit stores its shared atlas at `models/village_props/atlas/props_<theme>.webp`, referenced by each GLB as `../atlas/props_<theme>.webp`.
