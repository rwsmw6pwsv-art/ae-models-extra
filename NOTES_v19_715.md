# ae-models-extra v19 - #715 A7 talking-head portraits

Michael's approval, Thu Dec 10, 2026, 7:26 PM CT (relayed by COO): "Approve all 16 portraits with the dark glow backdrop".

16 talking-head portraits (540x810 JPEG, King-card size): the Advisor (own face crop of the approved A2), 13 Chiefs (A1 rig, per-empire 2048 px trim textures) and the dedicated patrol captain and messenger (raw Meshy models, 60 credits in total). Dark empire-tinted glow backdrop, no baked frame. The Shangri-La leader is titled Chief (Michael, Dec 10, 7:12 PM CT).

Additive: a new commit on top of v18 (15f8677) and the new tag v19. No earlier tag is moved or deleted; no force-push. v8 stays reserved for #142.

## New (all under models/intro/A7-talking-heads/)

- advisor.jpg, chief_<empire>.jpg (13), patrol_captain.jpg, messenger.jpg
- portraits.json - speaker, empire id, name, title, file and SHA-256 for each portrait (the manifest for this part)
- FROZEN.md, HANDOFF.md - file list with SHA-256, sizes, crop rules, id map

Raw renders, concept images, Meshy raw models and logs, and the v1 stand-ins are not in the tag.

## Not changed

- models.manifest.json is untouched: it lists GLB models (forward/up axes), and these are images. portraits.json is the manifest for A7.
