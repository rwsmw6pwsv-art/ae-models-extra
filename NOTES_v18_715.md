# ae-models-extra v18 - #715 A4 raid hamlets

Michael's approval, Thu Dec 10, 2026, 6:41 PM CT (relayed by COO): "Approve the A4 raid hamlets look".

COO rulings applied: one pale extract banner tinted by the engine; red-brown granary roof; VFX owns the fire, so the baked flame tongues were removed from granary_burning; one granary, in hamlet 1 only; single-state hamlets. Units: raid world units (wu) at scale 1.0; city-native equivalent = wu / 8.85 (see HANDOFF.md).

Additive: a new commit on top of v17 (21b37a2) and the new tag v18. No earlier tag is moved or deleted; no force-push. v8 stays reserved for #142.

## New (all under models/intro/A4-raid-hamlets/)

- hamlet_a/hamlet_a_lod{0,1,2}.glb - hamlet 1 (granary hamlet)
- hamlet_b/hamlet_b_lod{0,1,2}.glb - hamlet 2 (patrol hamlet)
- granary/granary_lod{0,1,2}.glb - granary intact
- granary_burning/granary_burning_lod{0,1,2}.glb - granary burning (no baked flames)
- granary_burned/granary_burned_lod{0,1,2}.glb - granary burned out
- extract_banner/extract_banner_lod{0,1,2}.glb - extract banner, 18.02 wu
- FROZEN.md, HANDOFF.md - file list with SHA-256, placement, state swap, tint, units

18 GLBs, one shared neutral set, meshopt + WebP. 0 Meshy credits.

## Also updated (bookkeeping only)

- models.manifest.json: 18 entries added at the end (one per GLB). No existing entry changed or removed.
