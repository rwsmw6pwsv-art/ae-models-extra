# ae-models-extra v24 — From-scratch replacement dragon (base + 13 Special + 13 Rare skins + LOD0–2)

Approval: Michael approved the from-scratch replacement dragon Dec 29, 2026 (~1:23 AM CT, relayed by COO) to replace `mega_dragon` and unblock #591–#594. Meshy credits spent in this publish pass: 0.

Additive: new commit on top of v23 (`2b0a0e9`) and new annotated tag `v24`. No earlier file changed except appended entries in `models.manifest.json`; no existing tag moved or deleted; no force-push. `v8` remains reserved for #142.

## New (all under `models/dragons/replacement/`)

- `base/ae_dragon_base{,_lod0,_lod1,_lod2}.glb` — base replacement dragon (from `v8` rig + `v6` Blender LODs)
- `special/<empire>/ae_dragon_<empire>_special{,_lod0,_lod1,_lod2}.glb` — 13 approved E4 empire builds + Special skins
- `rare/<empire>/ae_dragon_<empire>_rare{,_lod0,_lod1,_lod2}.glb` — 13 approved E4 empire builds + Rare skins (glowing brow mark baked into basecolor + MR; identical geometry/skeleton to Special)
- `SHA256SUMS`, `SIZES.md` — full checksums and per-file triangle/size table (108 GLBs, 78.44 MB total)

## Technical Summary

- **Compression & format:** `EXT_texture_webp` + `EXT_meshopt_compression` + `KHR_mesh_quantization` across all 108 GLBs. Full: 2048x2048 WebP (basecolor, normal, MR), 17,901–19,572 tris (2.55–2.69 MB). LOD0: 512x512 WebP (basecolor, MR), 1,492–1,507 tris (108–131 KB). LOD1: 256x256 WebP, 694–700 tris (58–65 KB). LOD2: 128x128 WebP, 345–350 tris (36–38 KB).
- **Validation:** 108/108 PASS `gltf-transform validate` (0 errors); 1 mesh / 1 primitive (1 draw call) / 1 material (`Dragon_Skin`) each; 57-joint skeleton identical across all 108 GLBs.
- **Clip parity:** 100% name and duration parity with `mega_dragon.glb` on all 11 clips (`Appearance`, `Beam|Roar`, `Combo Hit`, `Death`, `Fire Balls`, `Flame Blast`, `Idle`, `Roar`, `Strike Swoop`, `Talon Smash`, `Wind Blast|Wing Slap`). LODs carry 0 anims and bind to `full` via `shareUnitLodSkeleton`.
- **Oath-collar (#858):** `oathCollar.ts` already falls through to `E4_COLLAR_FITS[empire]` when `Bip001 Neck2_040_49` is absent, attaching cleanly to `Bip001 Neck1` (and `Bip001 Neck2` for Siberia and Thule, with Thule using the crest-gap collar). Base dragon fallback fit: `Bip001 Neck1`, `offset: [0, -0.052, 0]`, `scale: 1.05`, `squashX: 0.72`.
- **Host note:** `ae-models-extra` v24 is over jsDelivr's 50 MB package cap, so `modelHost.ts` falls through to `raw.githubusercontent.com` at `refs/tags/v24` (same as v19+).
