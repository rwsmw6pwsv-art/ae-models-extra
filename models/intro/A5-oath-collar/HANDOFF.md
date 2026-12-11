# A5 Dragon oath-collar — Engineer handoff

Ticket #715 (epic #705 First Crown), spec A5 "Dragon oath-collar + collar-break VFX". Michael, Dec 10, 2026, 6:03 PM CT: "Approve the A5 collar look, including the Thule gap; collar on the young dragon only". Frozen (see `FROZEN.md`).

**Worn by the young dragon only** (shared E4 dragon rig). Not the Chief.

## Published version

- Repo: `rwsmw6pwsv-art/ae-models-extra`
- Tag: **PENDING** · Commit: **PENDING**
- The copy of this HANDOFF inside the commit has no SHA, because a commit cannot contain its own SHA. The staging copy has it once the tag is pushed.
- Wire from the tag, not from the staging paths below.

## Files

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

- **Which files for which build:** the 12 builds other than Thule use `a5_collar_{intact,broken}_lod{0,1,2}.glb`. **Thule uses `a5_collar_thule_{intact,broken}_lod{0,1,2}.glb`** (same clip, same materials, but an open gap at the top of the ring where the crest passes). Do not use the standard files on Thule: at Thule they need scale ~1.52.
- glTF 2.0, Y up, **ring axis +Z (dragon forward), chain hangs −Y (throat)**. Origin at the ring centre. Units metres. At scale 1.0: outer 27.6 cm, inner (lining) 20.6 cm, band 6.7 cm along the axis, chain 11.6 cm below the ring.
- Packed with meshopt + WebP + quantization (`EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_mesh_quantization`).

## Attach (rigid, no skinning)

- Parent the collar rigidly to the neck bone of the dragon: `Bip001 Neck1` for all builds except **Siberia and Thule, which use `Bip001 Neck2`**.
- The per-build position is in `fit/a5_neck_fit.json` -> `builds_v3.<build>`:
  - `translation`: the collar centre (the GLB origin) in the **dragon rest-pose glTF frame** (+Y up, +Z forward, metres).
  - `bone`: the bone to parent to.
  - The table below also gives the **offset from that bone's rest position** (collar centre minus bone rest position), for engines that set a local offset on the bone.
- Orientation: no rotation; the collar's ring axis stays +Z and the gap of the Thule variant must face up (+Y).

## Scale and squash

- Apply the per-build **uniform scale** and, on top of it, the **in-engine lateral squash** `squash_x` (collar local x, the lateral axis). Both are fit parameters in `fit/a5_neck_fit.json` (`builds_v3`), **not baked into the GLBs**. Combined local scale = (uniform x squash_x, uniform, uniform) in collar-local (x, y, z).
- Tartaria and Sahul keep the round ring (squash 1.00).

| Build | Bone | Collar centre in dragon rest pose (x, y, z) | Offset from the bone (x, y, z) | Uniform scale | Squash x (in-engine) | Side slack mm | Top slack mm | Max pen mm | Files |
|---|---|---|---|---:|---:|---:|---:|---:|---|
| alaska | `Bip001 Neck1` | 0.000, 0.194, 0.795 | 0.0000, -0.0617, 0.0000 | 1.16 | 0.65 | 12 | 9 | 0.50 | a5_collar_* |
| asgard | `Bip001 Neck1` | 0.000, 0.222, 0.833 | 0.0000, -0.0579, 0.0000 | 1.13 | 0.65 | 9 | 9 | 0.28 | a5_collar_* |
| atlantis | `Bip001 Neck1` | 0.000, 0.216, 0.861 | 0.0000, -0.0506, 0.0000 | 1.04 | 0.65 | 9 | 8 | 0.42 | a5_collar_* |
| cape | `Bip001 Neck1` | 0.000, 0.228, 0.795 | 0.0000, -0.0522, 0.0000 | 0.98 | 0.65 | 6 | 5 | 0.13 | a5_collar_* |
| egypt | `Bip001 Neck1` | 0.000, 0.292, 0.810 | 0.0000, -0.0049, 0.0000 | 1.31 | 0.65 | 28 | 10 | 0.26 | a5_collar_* |
| eldorado | `Bip001 Neck1` | 0.000, 0.245, 0.819 | 0.0000, -0.0451, -0.0003 | 0.93 | 0.65 | 3 | 6 | 0.33 | a5_collar_* |
| lumuria | `Bip001 Neck1` | 0.000, 0.227, 0.810 | 0.0000, -0.0449, 0.0000 | 0.96 | 0.65 | 6 | 7 | 0.13 | a5_collar_* |
| mayan | `Bip001 Neck1` | 0.000, 0.222, 0.790 | 0.0000, -0.0461, 0.0000 | 0.89 | 0.65 | 2 | 4 | 0.00 | a5_collar_* |
| sahul | `Bip001 Neck1` | 0.000, 0.204, 0.845 | 0.0000, -0.0500, -0.0003 | 0.96 | 1.00 | 34 | 3 | 0.20 | a5_collar_* |
| siberia | `Bip001 Neck2` | 0.000, 0.185, 0.928 | 0.0000, -0.0570, -0.0003 | 0.9 | 0.69 | 0 | 6 | 0.01 | a5_collar_* |
| sumer | `Bip001 Neck1` | 0.000, 0.196, 0.780 | 0.0000, -0.0597, 0.0000 | 1.02 | 0.66 | 0 | 6 | 0.07 | a5_collar_* |
| tartaria | `Bip001 Neck1` | 0.000, 0.238, 0.910 | 0.0000, -0.0212, 0.0000 | 1.27 | 1.00 | 35 | 22 | 0.40 | a5_collar_* |
| thule | `Bip001 Neck2` | 0.000, 0.230, 0.905 | 0.0000, -0.0480, -0.0003 | 1.025 | 0.70 | 9 | gap | 0.00 | a5_collar_thule_* |

## Break

- Broken files: 4 pieces (`seg_A` carries the chain boss, `seg_B`, `seg_C`, `chain`), origins at each piece's centroid.
- Clip **`Break`: 48 frames at 30 fps = 1.6 s** (assembled -> pieces drift apart around frame 12 -> fallen at frame 48, falling along −Y). **The rest pose stored in the file is the fallen pose (last frame)**: an engine that does not play the clip shows the broken state. To show the break, play `Break` from its first frame.
- In the Thule broken variant the 180° seam falls inside the gap, so pieces B and C each end at the gap edges.
- The "bright crack of light" is VFX, not in the model.

## `broken_edge` material

Flat dark steel: base colour (0.13, 0.12, 0.115), metallic 0.85, roughness 0.55, no texture. It is on the break-cut caps of the broken files and on the gap-cut caps of the Thule files.

## Thule note

- Thule fit: `Bip001 Neck2`, collar centre y 0.230 (0.048 below the Neck2 bone), scale 1.025, squash 0.70, penetration 0.0 mm, gap half-width 3.2 cm collar-local.
- **Thule side slack is about 9 mm, which is tight.** If the Thule neck or crest changes (new rig, new mesh, new pose), re-run `tools/thule_verify.py` in the staging folder (it checks the gap-variant GLB against the dragon surface) before reusing these numbers.

## Fit JSON

`models/intro/A5-oath-collar/fit/a5_neck_fit.json` in the tag (staging `fit/a5_neck_fit.json`). Use `builds_v3`. The older `builds` key is the v1 fit, kept for reference only.
