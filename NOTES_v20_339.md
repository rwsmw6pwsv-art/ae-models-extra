# ae-models-extra v20 - #339 v2 biome field-edge dressing kits

Approvals: Michael, Dec 15, 2026, 1:21 PM CT (relayed by COO): keep the procedural low-poly style and fix the flagged weak spots; 8 pieces per biome; enlarge the low pieces so they read from the battle camera; no Meshy. Dec 15, 5:46 PM CT: keep v2 sizes and tune instance scale per quality tier in #341. Dec 15, 5:49 PM CT (relayed by COO): integrate the #339 field-edge art via #341; lift jungle about 6%, re-QA, then publish a new additive tag. QA: v2 PASS with notes; jungle lift PASS (/workspace/qa/r339-v2/).

Additive: a new commit on top of v19 (b0b409d) and the new tag v20. No earlier tag is moved or deleted; no force-push. v8 stays reserved for #142. 0 Meshy credits (procedural).

## New (all under models/terrain/field_dressing/)

- `<biome>/ae_field_<biome>_<piece>_lod0.glb` and `_lod1.glb` - 10 biomes x 8 pieces x 2 LODs = 160 GLBs
- `atlas/dressing_<biome>.webp` - 10 separate 512x512 atlases, one per biome (same bytes as the atlas embedded in that biome's GLBs)
- `SIZES.md` - per-piece size table (exact bounding boxes, enlarge factor, tris, screen px at the opening camera)
- `SHA256SUMS` - SHA-256 of the 160 GLBs and 10 atlases

Biomes: desert, savanna, mediterranean, jungle, forest, grass, steppe, mountain, ice, tundra.

## Spec

- Triangles: LOD0 35-596 (limit 600); LOD1 12-194 (mean about 23% of LOD0).
- Units: metres, Y-up (+Y), forward +Z, origin at ground centre, base at y=0. No node transforms.
- Material: one double-sided material per file, metallic 0, roughness 0.92. Texture: one 512x512 WebP atlas embedded via EXT_texture_webp.
- Size: 160 GLBs 12,889,332 bytes (atlas embedded in each); 10 atlases 657,152 bytes.
- Jungle atlas: brightened x1.06 (sRGB multiply) so jungle kit/ground brightness is >= 0.80 on both QA masks (LOD0 0.878 / 0.848, LOD1 0.851 / 0.815). Geometry unchanged.
- v2 fixes vs v1: clustered smooth broadleaf crowns; layered acacia umbrella tiers; fern height/width 0.35 -> 0.74; thicker and larger slabs; dry scrub / thorn bush / sagebrush with crossed cards plus a core.
- Enlarge vs v1 (baked into the meshes): low pieces x1.45 base (#136 precedent: small battle rock 1.7 -> 2.43 m); smaller low pieces raised to about 2.4 m; slabs x1.65-2.45; tall pieces (trees, palms, cypress, snags, ice) x1.0. Per-piece factors in SIZES.md.
- Known: dead_snag / dead_snag_snow LOD1 is nearly flat front-to-back, inherited from v1, accepted.

## Instance scale

The per-quality-tier instance scale is handled in game issue #341 (Engineer's lane-aware scatter), not baked into these files. Files are at the frozen v2 sizes.

## Also updated (bookkeeping only)

- models.manifest.json: 160 entries added at the end (one per GLB). No existing entry changed or removed.
