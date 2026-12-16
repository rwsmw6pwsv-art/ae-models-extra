# #333 village props kit - sizes (v21)

Sizes in bytes. Each GLB references its theme atlas by the external relative URI `../atlas/props_<theme>.webp` (WebP + meshopt: EXT_meshopt_compression, EXT_texture_webp, KHR_mesh_quantization).

| folder | files | bytes |
|---|---:|---:|
| atlas/ (5 x 512 px WebP, one per theme) | 5 | 166,108 |
| neutral/ (20 props x LOD0/LOD1) | 40 | 279,664 |
| sand/ | 40 | 279,268 |
| forest/ | 40 | 279,528 |
| jungle/ | 40 | 279,320 |
| snow/ | 40 | 279,284 |
| **GLBs + atlases** | **205** | **1,563,172** |
| placements/ (32 runs + index.json + SCHEMA.md) | 34 | 422,647 |

Per theme, GLBs plus that theme's atlas: neutral 317,858; sand 317,394; forest 308,840; jungle 310,572; snow 308,508.
Triangles per theme are unchanged from fix 3: LOD0 6,276, LOD1 3,818 across the 40 GLBs.

One shared atlas per theme (option a): stone and wood cells share one 512 px atlas, and each piece gets its colour from a per-piece linear baseColorFactor multiplier.
