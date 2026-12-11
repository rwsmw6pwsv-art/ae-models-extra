# A7 Talking-head portraits - FROZEN

- **Frozen:** Thu Dec 10, 2026 (CT), as approved (v2 set).
- **Michael, Dec 10, 2026, 7:26 PM CT (relayed by COO): "Approve all 16 portraits with the dark glow backdrop".**
- Earlier rulings (Dec 10, 7:12 PM CT): the patrol captain and messenger are dedicated Meshy models (60 credits, raw output kept, posed for the portrait only); the Shangri-La leader is a **Chief** (same portrait, title "Chief" in portraits.json).
- Staging folder: /workspace/assets/intro-705/A7-talking-heads/. Engineer wires from the published tag (see HANDOFF.md), not from staging.

## Files (16 JPEG portraits + manifest)

| File (staging) | Path in tag | Bytes | SHA-256 | Speaker |
|---|---|---:|---|---|
| out/portraits/advisor.jpg | models/intro/A7-talking-heads/advisor.jpg | 54199 | `4e06c8dd84651ce4beb32b18f8d45068851ec09afa2de7afc15e5d4665a2d67d` | advisor |
| out/portraits/chief_asgard.jpg | models/intro/A7-talking-heads/chief_asgard.jpg | 86672 | `f410ac151deefe0905f28c3f422b71cfd4c8074b887fc769684b6dea8fedb5e5` | chief / asgard |
| out/portraits/chief_eldorado.jpg | models/intro/A7-talking-heads/chief_eldorado.jpg | 81010 | `68775a6184ca670f726d6d8f819f4d282cb4c997a6b02faf55cbb012aa1a063f` | chief / eldorado |
| out/portraits/chief_mayan.jpg | models/intro/A7-talking-heads/chief_mayan.jpg | 81041 | `ea785c7c0a90ac78799f3c359ee6725438df805ab8da6c2c9a45117db0aca18c` | chief / mayan |
| out/portraits/chief_tartaria.jpg | models/intro/A7-talking-heads/chief_tartaria.jpg | 80912 | `6748f144808c8d5e46c4205be98fb75829f21f62f5513f93d64b884ba0dfcf60` | chief / tartaria |
| out/portraits/chief_siberia.jpg | models/intro/A7-talking-heads/chief_siberia.jpg | 79399 | `e06c161b24ec6141dfa4bdb75ded317e50ff12e283683a8a11c747760378617f` | chief / siberia |
| out/portraits/chief_lumuria.jpg | models/intro/A7-talking-heads/chief_lumuria.jpg | 79995 | `90ba62f0a56eb555d17ce6a7b091e853327c7e437f550c7db381a270efe456a8` | chief / lumuria |
| out/portraits/chief_egypt.jpg | models/intro/A7-talking-heads/chief_egypt.jpg | 80049 | `d103130a3d2cc9f0b77b5d512d57ef72fc680753d1ae17dcf82bbb5e78efaaf0` | chief / egypt |
| out/portraits/chief_sumer.jpg | models/intro/A7-talking-heads/chief_sumer.jpg | 79453 | `27bac508d185a3789ab4d44bb04b97c7e098d4102d2bea70288d959c946ff948` | chief / sumer |
| out/portraits/chief_cape.jpg | models/intro/A7-talking-heads/chief_cape.jpg | 80891 | `b9022b9d2a17788ef6eb92d294738717b3b1c614eefbe5829a89f3084a8e1f94` | chief / cape |
| out/portraits/chief_sahul.jpg | models/intro/A7-talking-heads/chief_sahul.jpg | 84394 | `84848dc86e228d50d6de4c1da142f61489056557d59ccd34c8ba9c31b1f1aab9` | chief / sahul |
| out/portraits/chief_thule.jpg | models/intro/A7-talking-heads/chief_thule.jpg | 80801 | `911659e71d8197a6f97ead7b94aad6b92ca3a3cacae5dfeb2a0a3f0da8726102` | chief / thule |
| out/portraits/chief_alaska.jpg | models/intro/A7-talking-heads/chief_alaska.jpg | 78915 | `47f7a0e2cdb2402415e418207811f9a7989da737cfbcbd04f4ec8c6a2e12cb77` | chief / alaska |
| out/portraits/chief_atlantis.jpg | models/intro/A7-talking-heads/chief_atlantis.jpg | 81817 | `691def27b2ea1c994e06191e32dcde5487eef021c07428f140ff79970445b47a` | chief / atlantis |
| out/portraits/patrol_captain.jpg | models/intro/A7-talking-heads/patrol_captain.jpg | 60684 | `060e8108dfbe8984506c9e2ede8b3a28fffb74af62151eaec7fb877a76c55de4` | patrol_captain |
| out/portraits/messenger.jpg | models/intro/A7-talking-heads/messenger.jpg | 51961 | `0fef708e582c38f75f967e5275cc60193b748ccc5b6f7e71bb64db049a20ab58` | messenger |
| out/portraits.json | models/intro/A7-talking-heads/portraits.json | 6561 | `0a038c52e2d5c4e1d7d30c226184a95d3b49947fd92e024239729b97c5567e16` | (manifest) |

All portraits are 540x810 JPEG (the same 2:3 card size as the King cards), 48-85 KB each. The render passes use transparent PNGs composed on a dark empire-tinted glow backdrop; no frame is baked in.

## Sources (look kept as approved)

- advisor: A2 rigged master with 2K textures (the unpacked twin of v15), own face crop.
- 13 chiefs: A1 rig + 2048 px per-empire trim textures (same look as v16).
- patrol_captain, messenger: raw Meshy models (1500 / 1492 tris), no post-processing. 60 Meshy credits in total (30 + 30).
- Excluded from the tag: raw renders, concept images, Meshy raw models and logs, v1 stand-ins.

## Checks

Fresh-clone check: every file decodes as a 540x810 JPEG, SHA-256 matches portraits.json, no unlisted files, no secret patterns. Self-review (mine): v1 3 rounds, v2 1 round, 0 open (review/critic_metrics.json, review/a7_sheet_v2.jpg).
