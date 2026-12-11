# A4 Raid hamlets - Engineer handoff

Ticket #715 (epic #705 First Crown), spec A4 "Raid hamlets (2) + granary prop + extract banner | 1 kit | Re-use the Village Raid scene; the granary needs a burnable state". Michael, Dec 10, 2026, 6:41 PM CT (relayed by COO): "Approve the A4 raid hamlets look". Frozen (see `FROZEN.md`).

## Published version

- Repo: `rwsmw6pwsv-art/ae-models-extra`
- Tag: **v18**, additive on top of v17 (21b37a2). The copy of this HANDOFF inside the commit cannot contain its own SHA; the publish report and the staging copy carry the tag object and commit SHAs.
- Wire from the tag, not from the staging paths.

## Files

6 pieces x 3 LODs, one shared neutral set, packed with meshopt + WebP + quantization (`EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_mesh_quantization`).

| File (staging) | Path in tag | Bytes | SHA-256 | Tris | Size l x h x d (wu) |
|---|---|---:|---|---:|---|
| `out/hamlet_a/hamlet_a_lod0.glb` | `models/intro/A4-raid-hamlets/hamlet_a/hamlet_a_lod0.glb` | 88,036 | `c3ef2c6b54ad5b60fa4b3ba153711341d5bebfb9ed794b37e3a131ca49c04b2e` | 1512 | 54.25 x 6.67 x 47.27 |
| `out/hamlet_a/hamlet_a_lod1.glb` | `models/intro/A4-raid-hamlets/hamlet_a/hamlet_a_lod1.glb` | 31,320 | `5035d3a110ddb55b83ea26c198e36c640dcfeb5dca164fe6cc1e5efd73e344dd` | 621 | 53.95 x 6.67 x 47.27 |
| `out/hamlet_a/hamlet_a_lod2.glb` | `models/intro/A4-raid-hamlets/hamlet_a/hamlet_a_lod2.glb` | 16,248 | `8e8839d1ff14207ef6de640e4027f17757d55d19306db88449a7d88ba2b5e489` | 420 | 53.95 x 5.80 x 47.27 |
| `out/hamlet_b/hamlet_b_lod0.glb` | `models/intro/A4-raid-hamlets/hamlet_b/hamlet_b_lod0.glb` | 92,596 | `2aab4a592e673517875515aa871e4316e8c5f148844212b73364a305765f5235` | 1770 | 57.20 x 8.64 x 49.29 |
| `out/hamlet_b/hamlet_b_lod1.glb` | `models/intro/A4-raid-hamlets/hamlet_b/hamlet_b_lod1.glb` | 34,636 | `6846b35e7c4e91398fcce0d2c980c3a471706c9f5abf30385870e091b890a4f0` | 801 | 56.89 x 8.64 x 49.29 |
| `out/hamlet_b/hamlet_b_lod2.glb` | `models/intro/A4-raid-hamlets/hamlet_b/hamlet_b_lod2.glb` | 18,196 | `6155e35fc8202d7104c8bac77fe0e1cf2eaf0fa9bab9fdeb88b86d5d83c75504` | 526 | 56.89 x 8.64 x 49.29 |
| `out/granary/granary_lod0.glb` | `models/intro/A4-raid-hamlets/granary/granary_lod0.glb` | 68,328 | `0278cfe9c0085840c5090ea0907d97c10e34a821cf1e85ab6d6285a8277991e7` | 366 | 6.20 x 9.10 x 7.36 |
| `out/granary/granary_lod1.glb` | `models/intro/A4-raid-hamlets/granary/granary_lod1.glb` | 23,572 | `66920b8f0bf8a96f4574ccc4039433d90738d35d7344ba50571039fad6495dd2` | 177 | 6.20 x 9.10 x 7.36 |
| `out/granary/granary_lod2.glb` | `models/intro/A4-raid-hamlets/granary/granary_lod2.glb` | 8,828 | `2d2e893e1da93e6f842af9b875611bec5c201f279346e658b1d0b06f9d575211` | 24 | 6.20 x 8.98 x 6.20 |
| `out/granary_burning/granary_burning_lod0.glb` | `models/intro/A4-raid-hamlets/granary_burning/granary_burning_lod0.glb` | 67,112 | `d182ee0e32f1cce28b0ed3443291115cd76ea9a04852969527ba63be3952bd73` | 294 | 6.20 x 9.10 x 6.20 |
| `out/granary_burning/granary_burning_lod1.glb` | `models/intro/A4-raid-hamlets/granary_burning/granary_burning_lod1.glb` | 23,952 | `84cfb7177986ed12e8dc51f6a4961a5759aa87aba8c06807d6fed207316c6d54` | 204 | 6.20 x 9.10 x 6.20 |
| `out/granary_burning/granary_burning_lod2.glb` | `models/intro/A4-raid-hamlets/granary_burning/granary_burning_lod2.glb` | 11,460 | `6a77374b9eebbfa406bd0acfee8581a196f39ef3433c3f0db3cd7dbad86bcec0` | 152 | 6.20 x 8.98 x 6.20 |
| `out/granary_burned/granary_burned_lod0.glb` | `models/intro/A4-raid-hamlets/granary_burned/granary_burned_lod0.glb` | 65,248 | `e032db224f32f2dfbd3c996fd32e31f80d3c20d8180206ee3d859f29d2b8bb8f` | 187 | 7.65 x 5.83 x 5.00 |
| `out/granary_burned/granary_burned_lod1.glb` | `models/intro/A4-raid-hamlets/granary_burned/granary_burned_lod1.glb` | 23,016 | `8a509b407d4ea648a4a65ed2f224bb0e00cd133e78d3790567c5291451d53d56` | 149 | 6.32 x 5.83 x 5.00 |
| `out/granary_burned/granary_burned_lod2.glb` | `models/intro/A4-raid-hamlets/granary_burned/granary_burned_lod2.glb` | 10,264 | `1bc0e6be403be3c43ca5dce0df98ed7bbbd9ddad28e7ea0d5d22c8686d9b02e4` | 103 | 4.87 x 5.83 x 4.87 |
| `out/extract_banner/extract_banner_lod0.glb` | `models/intro/A4-raid-hamlets/extract_banner/extract_banner_lod0.glb` | 69,332 | `4e8e17a9630e574cc1cf2c71f05444fd26b73b17c7a4ca9b5479a907a43ef4b6` | 338 | 8.90 x 18.02 x 9.15 |
| `out/extract_banner/extract_banner_lod1.glb` | `models/intro/A4-raid-hamlets/extract_banner/extract_banner_lod1.glb` | 24,352 | `143e594aa05d75f396fc6d62e07ff82a40c9f11d2f5dfc5447fee4617f4ce0e3` | 184 | 6.54 x 18.02 x 5.27 |
| `out/extract_banner/extract_banner_lod2.glb` | `models/intro/A4-raid-hamlets/extract_banner/extract_banner_lod2.glb` | 10,108 | `3bf00f5eb994a21858ee3d0131fb6d8b34abd4f0af8f22944e69572e8ce42c85` | 81 | 6.20 x 18.00 x 5.14 |

Paths in the tag: `models/intro/A4-raid-hamlets/<piece>/<piece>_lod{0,1,2}.glb`.

## Units and axes

- **Units: raid world units (wu).** 1 unit = 1 wu, the Village Raid scene unit; man = 2 wu (`UNIT_H.man`). **Place at scale 1.0.**
- **City-native equivalent:** city-native units = wu / 8.85 (live `gate_large` 12.5 wu / 1.415 native). So if a host uses the city native scale, multiply A4 by 1/8.85 = 0.1130.
- glTF 2.0, Y up, +Z front. Hamlet origins = hamlet centre, ground y=0. Granary states and banner: ground centre of the footing / cairn.

## Placement

- Hamlet files are whole merged hamlets (houses, props, fences); origin at the hamlet centre, ground y = 0.
- `hamlet_a` = hamlet 1 (the granary hamlet). Its spot at (12, -20) is left **empty**: place `granary` at **x = 12, z = -20, rotY = -31 deg** (hamlet-local; faces the longhouse). The hamlet 1 file does not contain a granary.
- `hamlet_b` = hamlet 2 (patrol hamlet): barn at the centre, watch/horn post at (14, -20). No granary (COO ruling: one granary, in hamlet 1 only).
- Hamlet spots use the same five positions as the crude boxes in the live VillageRaidScreen `Hamlet`: (0,0), (22,14), (-18,16), (12,-20), (-16,-12). Hamlet radius 33.1 / 30.6 wu (live crude 26.8; villageRadius 60).
- Hamlets are single-state: no looted or burned hamlet variants. Only the granary changes state.
- `extract_banner` replaces the live gold extract cylinder (radius 1.2, height 18) at `VR_EXTRACT`; same height, 18.02 wu.

**hamlet_a** spots (x, z in wu, hamlet-local):

| item | x | z |
|---|---:|---:|
| longhouse | 0 | 0 |
| cottage | 22 | 14 |
| cottage | -18 | 16 |
| shed | -16 | -12 |
| haystack | -21 | -7 |
| haystack | 25 | -5 |
| well | 11 | 5 |
| woodpile | -9 | 6 |
| barrels | 5.2 | 7.6 |
| crates | 18 | 5.5 |
| rack | -11 | -2 |
| block | -7 | 12 |
| cart | 6.5 | -9 |
| haystack | -26 | -18 |
| barrels | -24 | 10 |
| **granary (separate piece, anchor)** | 12 | -20 |

**hamlet_b** spots (x, z in wu, hamlet-local):

| item | x | z |
|---|---:|---:|
| barn | 0 | 0 |
| cottage | 22 | 14 |
| crossgable | -20 | 16 |
| shed | -16 | -14 |
| watch | 14 | -20 |
| haystack | 26 | -6 |
| woodpile | -9 | 8 |
| cart | 10 | 8 |
| barrels | 7 | -7.5 |
| crates | 5.6 | 8 |
| rack | -12 | -4 |
| block | -6 | 13 |
| haystack | -28 | -4 |
| barrels | 18 | 6 |
| haystack | 22 | -18 |

## Granary state swap

- Three files on the **same footing, same pivot and same position/rotation**: `granary` (intact) -> `granary_burning` (burning) -> `granary_burned` (burned out). Swap the model at the same transform; no offset.
- Suggested order: intact until the dragon's breath; `granary_burning` while it burns; `granary_burned` when the fire dies.
- **Fire is owned by A10 (DragonBreath VFX).** `granary_burning` has **no baked flame tongues**. It has the half-collapsed roof with exposed rafters, charring, and a glow that is flat ember-cell surfaces only (interior floor, ember patches, glowing loft openings), not flame geometry. Suggested VFX anchors in granary-local wu: roof opening (0, 6.4, 0.25), front loft hatch (0, 4.5, 2.9), smoke column from (0, 9.0, 0).
- Heights: intact and burning 9.10 wu; burned ruin 5.83 wu (tallest post). Footing 6.2 x 6.2 wu.

## Banner tint

- One pale neutral banner. **Tint in the engine** (multiply the cloth/trim colour by the empire colour); no per-empire files. The cloth hangs on the +Z side of the pole, double sided, swallow-tail at the bottom.

## Approval and rulings

Michael, Dec 10, 2026, 6:41 PM CT (relayed by COO): "Approve the A4 raid hamlets look".

COO rulings applied (Dec 10, 2026, 6:41 PM CT):
1. One pale extract banner, tinted by the engine (no baked colours). The banner cloth uses the pale neutral cloth cell; the trim bands and diamond are the neutral trim/accent cells. Tint in the engine.
2. Granary roof stays red-brown shingles (matches the hamlet houses).
3. VFX owns the fire: the baked flame tongues were removed from `granary_burning` (all 3 LODs).
4. One granary, in hamlet 1 only.
5. The hamlets are single-state (no looted/burned hamlet variants).
Units: raid world units (wu) at scale 1.0.
