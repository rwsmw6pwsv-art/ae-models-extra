# ae-models-extra v23 - Pack 4 battlefield ruins + Pack 5 siege engines

Approval: Michael's look OK; COO approved additive publish Dec 21 2026. QA: /workspace/qa/assets-dec21/QA-REPORT-R2.md (both PASS). Meshy credits: 0 (Blender).

Additive: new commit on top of v22 (3b25987) and new annotated tag v23. No earlier file changed except appended entries in models.manifest.json; no tag moved; no force-push.

## New
- models/battle_ruins/ruin_{monolith_arch,fallen_obelisk,shrine_cluster}_lod{0,1}.glb (EXT_texture_webp, 1024 LOD0 / 512 LOD1)
- models/siege_engines/{battering_ram,siege_tower_closed,siege_tower_open,catapult}_lod{0,1}.glb (siege_tower_closed replaces the untextured white tower)
- SHA256SUMS in each folder; 14 manifest entries (+Z forward, +Y up)

Known non-blocking notes: siege LOD1 still 1024 WebP; siege doubleSided true; missing-tangents validator warning.
