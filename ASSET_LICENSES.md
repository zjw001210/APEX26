# Detailed racing models

All four original car models were created by **Dave Love SketchFab (@Tyler_Dave)** and are distributed by the creator under **Creative Commons Attribution 4.0**. The download dialogs explicitly required attribution and allowed commercial use.

Author https://sketchfab.com/Tyler_Dave

License https://creativecommons.org/licenses/by/4.0/

- 2026 Ferrari SF-26 https://sketchfab.com/3d-models/2026-ferrari-sf-26-e5ca6cecdc42449283f4bed27360f2a7
- 2026 Redbull RB22 https://sketchfab.com/3d-models/2026-redbull-rb22-0a3d24a58e0549d591a5a48c22eec383
- 2026 Mercedes W17 https://sketchfab.com/3d-models/2026-mercedes-w17-b806f1e70aa343219e7158169549b97b
- 2026 McLaren MCL40 https://sketchfab.com/3d-models/2026-mclaren-mcl40-96214ad5624f42a0861f77008f8d29e7

The original downloaded GLB files are retained under `assets26/original`. The game adapts their coordinate system and scale, quantizes positions and normals, compresses and resizes texture assets, separates rotating wheels and steering assemblies, recolours tyre compound markings, adapts the partner driver's number and name decals, adds the player driver and animated gloves, replaces LCD graphics with live telemetry, and implements distance-based detail selection. These modifications have not been endorsed by the original author, Formula 1, the teams or sponsors.

The original model geometry and visible bodywork details are retained for the player's car and nearby opponents. The original community model uploads have not been measured against factory CAD, so no numeric similarity percentage is claimed.

# Reference material

Photographs under `reference26` are used to inspect colours, markings and shapes. They are not bundled as photographs into the game. Brand vector marks in `brandmarks26.js` were retrieved from the Simple Icons project, whose icon paths are distributed under CC0. Trademark rights remain with the trademark owners.

The generated lion draft from the built-in image tool did not match the reference and has not been integrated.

# Detailed helmet base

The detailed helmet geometry is adapted from **F1 Helmet ZhouGuanyu 24**, created by **Miopass**, under **CC BY 4.0**.

Source https://sketchfab.com/3d-models/f1-helmet-zhouguanyu-24-1124fa1f754645d7b9d54de84009d463

Author https://sketchfab.com/miopass

Changes include coordinate normalization, scaling to the driver, shell and visor UV remapping, materials, texture reduction, and replacement of the original driver's graphics with the game's reconstructed 2026 driver paints. This is a shared modern helmet base, not a claim that all eight real drivers use an identical helmet shell.

A separate candidate, Hight detail racing helm by radityoarifn, was downloaded and inspected but was not used because its scanned surface and atlas were unsuitable for this game. Its original file is kept only as an unused candidate.
