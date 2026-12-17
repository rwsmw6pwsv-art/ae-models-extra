# ae-models-extra v22 - Raid art Pack 1 (raid ground tiles + sky)

Approval: Michael, Dec 16, 2026, 10:40 PM CT (verbatim, relayed by COO): "Approve Pack 1 — publish and hand to Engineer to wire into raids (recommended)".

Additive: a new commit on top of v21 (bbf7b8d) and the new annotated tag v22. No earlier tag is moved or deleted; no force-push. Meshy credits spent: 0 (procedural numpy noise, no downloaded textures).

QA: Pack 1 fix round 3 PASS (/workspace/qa/raid-art-pack1-r3/QA-pack1-r3.md).

## New (all under models/raid_ground/)

- `ground/<theme>/{grass,road,riverbank,crops,burnt}.webp` (1024) and `*_512.webp` (512), plus `grass_normal_512.webp` and `road_normal_512.webp`: 5 themes x 12 = 60 files
- `sky/<theme>_sky.webp`: 5 skies, 2048x1024 equirectangular, horizon at v=0.5
- `specs.json`: theme mapping, raid fog, encoding, engineer_notes
- `SHA256SUMS`: the 65 WebP files (paths relative to this folder, no self-hash)
- `SIZES.md`: size table

Themes: neutral, sand, forest, jungle, snow. Total 65 WebP files, 2,586,296 bytes (budget 2.6 MB).

## Accepted trade-offs (QA r3 notes)

- Encoded seam ratio: the strict numeric check (ratio <= 1.2) fails on 22/25 tiles at 1024 and 512 (worst 2.763). It passes on visual inspection: no edge or wrap line at 100% 2x2 zoom. Only uncompressed tiles pass numerically, and those are about 27.6 MB.
- sand/riverbank is at 74.6% of battle brightness, below the -15% threshold. It is kept as an intentional wet-bank darkening and reads naturally beside sand grass.
- mountain maps to snow (the least certain grouping). Secondary terrains grouped into a shared theme shift relative to their battle haze, e.g. alaska ice to snow, siberia steppe to sand.

## Manifest

- models.manifest.json is unchanged. It lists GLB models only (726 entries), and earlier texture-only releases (v10 backdrops, v19 portraits) did not add entries either.
