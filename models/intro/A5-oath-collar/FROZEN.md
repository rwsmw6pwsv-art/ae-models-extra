# A5 Dragon oath-collar — FROZEN

- **Frozen:** Thu Dec 10, 2026 (CT), as approved.
- **Michael's approval (Dec 10, 2026, 6:03 PM CT, relayed by COO):** "Approve the A5 collar look, including the Thule gap; collar on the young dragon only".
- **Worn by:** the young dragon only (shared E4 dragon rig). The Chief does not wear it.
- Staging folder: `/workspace/assets/intro-705/A5-oath-collar/`. Engineer wires from the published tag (see HANDOFF.md), not from staging.

## Files (packed, meshopt + WebP + quantization, 12 GLBs)

| File (staging) | Path in tag | Bytes | SHA-256 | Tris |
|---|---|---:|---|---:|
| `glb/final/a5_collar_intact_lod0.glb` | `models/intro/A5-oath-collar/a5_collar_intact_lod0.glb` | 144,928 | `b171a8930ad394c49046bc5815ff2db5fbf77becfb5b1cc79a25a2b67f894db7` | 2357 |
| `glb/final/a5_collar_intact_lod1.glb` | `models/intro/A5-oath-collar/a5_collar_intact_lod1.glb` | 57,768 | `bd8245379bbd3a0819fb37d32356efa69ec0586f56c3044b362970b457fd269d` | 1177 |
| `glb/final/a5_collar_intact_lod2.glb` | `models/intro/A5-oath-collar/a5_collar_intact_lod2.glb` | 23,828 | `08bf24fe6876635a5df0630c6da205eedf3a73f3aa68b6c40d45af617ffce362` | 589 |
| `glb/final/a5_collar_broken_lod0.glb` | `models/intro/A5-oath-collar/a5_collar_broken_lod0.glb` | 163,624 | `921063be047482e0882b4ea8d39b12a10b073b7b7c83da5ae6d0f00a37ed830f` | 3005 |
| `glb/final/a5_collar_broken_lod1.glb` | `models/intro/A5-oath-collar/a5_collar_broken_lod1.glb` | 74,184 | `f9f6ba457f5cd6dc9ff35f629f46002e8ad18ab9dfa494fcfe402eaf1f0a70b4` | 1499 |
| `glb/final/a5_collar_broken_lod2.glb` | `models/intro/A5-oath-collar/a5_collar_broken_lod2.glb` | 41,828 | `34008b80fbe7cf4d5dbe015e56462fa42ff807031efb695d95d3594e3e9bee55` | 746 |
| `glb/final/a5_collar_thule_intact_lod0.glb` | `models/intro/A5-oath-collar/a5_collar_thule_intact_lod0.glb` | 138,044 | `7dc86f0b006b311e82406d2d56815db3676715858ddfaf8b5cd744923598ba05` | 2254 |
| `glb/final/a5_collar_thule_intact_lod1.glb` | `models/intro/A5-oath-collar/a5_collar_thule_intact_lod1.glb` | 57,624 | `8397da7926188455f3b8668ebec88b23a022a367a9af853f789ff273891197aa` | 1126 |
| `glb/final/a5_collar_thule_intact_lod2.glb` | `models/intro/A5-oath-collar/a5_collar_thule_intact_lod2.glb` | 24,376 | `fdefd657620d44e7851c47ba1a9df40b3efbca630c4c825f4428ae6fc319099d` | 562 |
| `glb/final/a5_collar_thule_broken_lod0.glb` | `models/intro/A5-oath-collar/a5_collar_thule_broken_lod0.glb` | 159,116 | `55798267f999ecee54c7d3bbefffa1ed86473480467aab2422fcb17ed920ed7a` | 2762 |
| `glb/final/a5_collar_thule_broken_lod1.glb` | `models/intro/A5-oath-collar/a5_collar_thule_broken_lod1.glb` | 71,976 | `daa30f4594c9c0ef2553d23da640ad498fef72908ca5a73b68edcfa01d043c8e` | 1378 |
| `glb/final/a5_collar_thule_broken_lod2.glb` | `models/intro/A5-oath-collar/a5_collar_thule_broken_lod2.glb` | 40,600 | `07174fae28ab917804ddf8a30ddde6381040d60328f45166f8c55e51b462ff59` | 688 |

- **Standard files** (`a5_collar_{intact,broken}_lod{0,1,2}.glb`): 12 of the 13 E4 dragon builds.
- **Thule files** (`a5_collar_thule_{intact,broken}_lod{0,1,2}.glb`): Thule only. Open gap at the top of the ring where the crest passes (half-width 3.2 cm collar-local, 4.6 cm wide in the world at the Thule fit). The cut edges are capped with the same dark-steel `broken_edge` material as the break cuts.
- **Broken files:** 4 pieces (`seg_A`, `seg_B`, `seg_C`, `chain`), clip `Break` 48 frames at 30 fps = 1.6 s. **The rest pose of the file is the fallen pose (last frame)**; play the clip from the start to show the assembled ring breaking.
- **`broken_edge` material:** flat dark steel, base colour (0.13, 0.12, 0.115), metallic 0.85, roughness 0.55, no texture. On the break-cut caps of all broken files and on the gap-cut caps of the Thule files (the Thule intact files therefore have two materials).

## Fit

Per-build fit (rigid attach to the neck bone, uniform scale, in-engine lateral squash) is in `fit/a5_neck_fit.json`, key `builds_v3`. The squash is a fit parameter only; it is **not baked** into the GLBs. See HANDOFF.md for the table and how to apply it.

Look flags kept from the build: the two hidden inner eyelets were removed from all files; the Thule gap removes the top of the band where the crest passes (part of the top hinge plate). See `NOTES.md`.
