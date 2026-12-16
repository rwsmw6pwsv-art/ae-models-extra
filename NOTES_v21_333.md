# ae-models-extra v21 - #333 village props kit

Status: prepared locally, not tagged and not pushed. Publishing waits for COO's go-ahead.

Approvals and decisions (Michael, relayed by COO): look approved; publish after fixes and QA, then integrate via #335. Props go on the keep courtyard edges only, with the centre kept clear. Keep the 10 m market/courtyard for low-population villages. Timber in villages, stone in cities. One shared texture per theme, with per-piece colour multipliers (option a).
QA: fix4 assets PASS (/workspace/qa/r333-fix4/QA-333-fix4.md). Placement re-check PASS with notes (/workspace/qa/r333-fix4/QA-333-fix4-placements-r2.md).

Additive: a new commit on top of v20 (3ab671b). No earlier tag is moved or deleted.

## New (all under models/village_props/)

- `<theme>/<prop>_lod0.glb` and `_lod1.glb`: 5 themes (neutral, sand, forest, jungle, snow) x 20 props x 2 LODs = 200 GLBs
- `atlas/props_<theme>.webp`: 5 shared 512 px atlases, one per theme. Each GLB references its atlas by the external relative URI `../atlas/props_<theme>.webp`.
- `placements/`: the 32 #335 placement files `<theme>_<layout>_<band>.json`, plus index.json and SCHEMA.md. Their lod paths point to `models/village_props/<theme>/`.
- `SHA256SUMS`: SHA-256 of the 200 GLBs, 5 atlases and 34 placement files (239 entries, relative to this folder, no self-hash)
- `SIZES.md`: size table

## Placement rules

- Keep courtyard: props sit on the courtyard edges only. The clear-centre radius is padded by 0.1 m (village_small 23.92, village_large 24.36, city_small 26.37, city_large 29.32 m).
- Collisions use each theme's own building and temple footprints, decoded from the #332 approved GLBs.
- Minimum clearance of 0.15 m between any prop footprint and any building or temple footprint. The lowest run minimum is 0.152 m.
- The old 10 m pieces appear only in low-population village files.

## Also updated (bookkeeping only)

- models.manifest.json: 200 entries added at the end, one per GLB. No existing entry changed or removed.
