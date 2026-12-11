# ae-models-extra v17 — #715 A5 dragon oath-collar

Michael's approval, Thu Dec 10, 2026, 6:03 PM CT (relayed by COO): "Approve the A5 collar look, including the Thule gap; collar on the young dragon only".

Additive: a new commit on top of v16 (d59e70d) and the new tag v17. No earlier tag is moved or deleted; no force-push. v8 stays reserved for #142.

## New (all under `models/intro/A5-oath-collar/`)

- `a5_collar_{intact,broken}_lod{0,1,2}.glb` — standard collar, 12 of the 13 E4 dragon builds
- `a5_collar_thule_{intact,broken}_lod{0,1,2}.glb` — Thule only: open gap at the top of the ring where the crest passes
- `fit/a5_neck_fit.json` — per-build fit (`builds_v3`): bone, position, uniform scale, in-engine lateral squash (fit parameter, not baked)
- `FROZEN.md`, `HANDOFF.md` — file list with SHA-256, attach, scale/squash, Break clip, `broken_edge` material

## Also updated (bookkeeping only)

- `models.manifest.json`: 12 entries added at the end (one per GLB). No existing entry changed or removed.

## Content summary

- Worn by the young dragon only, not the Chief.
- Rigid attach to `Bip001 Neck1` (Siberia and Thule: `Bip001 Neck2`).
- Broken files: 4 pieces, clip `Break` 48 frames at 30 fps = 1.6 s; the file rest pose is the fallen pose.
- `broken_edge`: flat dark-steel material on the break-cut caps and the Thule gap-cut caps.
- Thule side slack is about 9 mm (tight): if the Thule neck changes, re-run `tools/thule_verify.py` in the staging folder.

## Repo size

v17 is a full snapshot like v15/v16 and is over 50 MB (see the publish report for the measured size).
