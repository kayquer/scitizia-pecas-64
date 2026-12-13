# Car Parts Low Poly 3D Models: 190 low poly car parts and upgrades (glTF/GLB, CC0)

🇬🇧 **English** · 🇧🇷 [Português](README.pt-BR.md) · 🇪🇸 [Español](README.es.md)

![Low poly car parts on a grass base: turbocharger, gearbox, roll cage, rear wing, brake discs and the other parts at level 5](docs/cover.jpg)

⬇️ **[Download the zip from the pack page](https://kkyqr.itch.io/car-parts-low-poly-3d-models)** (free, optional donation)

**Car Parts Low Poly 3D Models** is a free pack of **190 low poly 3D car parts** with a retro 64-bit look, ready for racing, garage and tuning games: **31 part types** (air filters, exhaust headers and systems, camshafts, flywheels, oil pans, radiators, engine control units, turbochargers, intercoolers, superchargers, clutches, gearboxes, differentials, driveshafts, springs, shock absorbers, anti-roll bars, skid plates, roll cages, weight reduction kits, brake pads, discs and calipers, brake bias pedal boxes, hydraulic handbrakes, rear wings, front bumpers, auxiliary lights, mud flaps, all-wheel-drive conversions and seam-welded shells), each one from the **stock factory part** through **five upgrade levels** (street, sport, competition, rally, full build), plus **4 special prize parts**. Every model is a binary glTF 2.0 (`.glb`) file of 6.1 to 107.1 KB with 24 to 1,480 triangles (414 on average), vertex colors and small 64 × 64 px grayscale textures with "nearest" filtering. Generic designs with no real brands.

![Mosaic of the 190 low poly car parts, from stock to full build](docs/all-models.jpg)

## At a glance

| | |
|---|---|
| Models | 190: 31 part types × levels (stock, n1 to n5) + 4 special |
| Sections | engine: intake and exhaust (18) · engine: internal tuning (25) · engine: electronic fuel injection (6) · turbo and supercharger (18) · transmission (25) · suspension and chassis (38) · brakes (24) · bodywork and aerodynamics (24) · conversions (12) |
| Format | binary glTF 2.0 (`.glb`), one model per file, textures embedded (also as PNG in `textures/`) |
| Triangles | 24 to 1,480 per part (average 414) |
| File size | 6.1 to 107.1 KB per file, textures included |
| Levels | Stock (`stock`), Street (`n1`), Sport (`n2`), Competition (`n3`), Rally (`n4`), Full build (`n5`), Special (`special`) |
| Materials | matte, gloss, carbon, rubber and light (lenses); the color is in the vertex colors and the 4 grayscale 64 × 64 px textures add the grain |
| Scale and axes | meters, Y up, centered on X/Z, base at y = 0 |
| Catalog | [`catalog.json`](catalog.json): part type, level, name, section, file, triangles, size and materials of every part, in English and Portuguese |
| Author | Kayque Rotondo |
| License | public domain, [CC0 1.0](LICENSE) |

## How to use

- Meters, Y up. Each file has a single node, centered on X/Z with its base at y = 0: it works for a garage showcase, a parts shop, an inventory, an upgrade screen or for mounting on a car.
- The colors are stored as vertex colors (with light baked shading); the textures are gray and only add grain. Turn on vertex colors in the material if your program does not do it by itself.
- The textures use "nearest" filtering when magnified, which gives the crisp close-up pixels of the 64-bit look.
- All levels of one part share the same framing: swap the file to animate the upgrade in place.

JavaScript example, using the glTF loader of your web 3D library:

```js
const turbo = (await gltfLoader.loadAsync("models/turbocharger/turbocharger_n3.glb")).scene;
turbo.traverse((o) => { if (o.isMesh) o.material.vertexColors = true; });
showcase.add(turbo);
```

## Engine: intake and exhaust

![Mosaic of the engine: intake and exhaust parts at every level](docs/engine-intake-and-exhaust.jpg)

### Air filter

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/air_filter/air_filter_stock.png" width="110" alt="Stock air filter, low poly car part (air filter, stock level)"> | Stock<br>`stock` | **Stock air filter**<br>[`air_filter_stock.glb`](models/air_filter/air_filter_stock.glb) | 180 | 52 cm × 17 cm × 33 cm | 14.8 KB |
| <img src="previews/air_filter/air_filter_n1.png" width="110" alt="Sport panel filter, low poly car part (air filter, street level)"> | Street<br>`n1` | **Sport panel filter**<br>[`air_filter_n1.glb`](models/air_filter/air_filter_n1.glb) | 152 | 30 cm × 6 cm × 22 cm | 15.3 KB |
| <img src="previews/air_filter/air_filter_n2.png" width="110" alt="Washable high-flow filter, low poly car part (air filter, sport level)"> | Sport<br>`n2` | **Washable high-flow filter**<br>[`air_filter_n2.glb`](models/air_filter/air_filter_n2.glb) | 180 | 37 cm × 15 cm × 15 cm | 14.1 KB |
| <img src="previews/air_filter/air_filter_n3.png" width="110" alt="Conical filter with cold air intake, low poly car part (air filter, competition level)"> | Competition<br>`n3` | **Conical filter with cold air intake**<br>[`air_filter_n3.glb`](models/air_filter/air_filter_n3.glb) | 224 | 39 cm × 22 cm × 26 cm | 17.4 KB |
| <img src="previews/air_filter/air_filter_n4.png" width="110" alt="Sealed airbox, low poly car part (air filter, rally level)"> | Rally<br>`n4` | **Sealed airbox**<br>[`air_filter_n4.glb`](models/air_filter/air_filter_n4.glb) | 292 | 43 cm × 22 cm × 26 cm | 23.2 KB |
| <img src="previews/air_filter/air_filter_n5.png" width="110" alt="Competition intake with ram-air scoop, low poly car part (air filter, full build level)"> | Full build<br>`n5` | **Competition intake with ram-air scoop**<br>[`air_filter_n5.glb`](models/air_filter/air_filter_n5.glb) | 316 | 46 cm × 38 cm × 26 cm | 25.2 KB |

### Exhaust header

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/exhaust_header/exhaust_header_stock.png" width="110" alt="Stock exhaust header, low poly car part (exhaust header, stock level)"> | Stock<br>`stock` | **Stock exhaust header**<br>[`exhaust_header_stock.glb`](models/exhaust_header/exhaust_header_stock.glb) | 308 | 42 cm × 34 cm × 15 cm | 23.3 KB |
| <img src="previews/exhaust_header/exhaust_header_n1.png" width="110" alt="Tuned 4-into-1 header, low poly car part (exhaust header, street level)"> | Street<br>`n1` | **Tuned 4-into-1 header**<br>[`exhaust_header_n1.glb`](models/exhaust_header/exhaust_header_n1.glb) | 412 | 42 cm × 29 cm × 19 cm | 29.9 KB |
| <img src="previews/exhaust_header/exhaust_header_n2.png" width="110" alt="4-2-1 header, low poly car part (exhaust header, sport level)"> | Sport<br>`n2` | **4-2-1 header**<br>[`exhaust_header_n2.glb`](models/exhaust_header/exhaust_header_n2.glb) | 488 | 42 cm × 46 cm × 19 cm | 34.4 KB |
| <img src="previews/exhaust_header/exhaust_header_n3.png" width="110" alt="Stainless steel 4-2-1 header, low poly car part (exhaust header, competition level)"> | Competition<br>`n3` | **Stainless steel 4-2-1 header**<br>[`exhaust_header_n3.glb`](models/exhaust_header/exhaust_header_n3.glb) | 488 | 42 cm × 49 cm × 19 cm | 34.6 KB |
| <img src="previews/exhaust_header/exhaust_header_n4.png" width="110" alt="Stainless steel competition header, low poly car part (exhaust header, rally level)"> | Rally<br>`n4` | **Stainless steel competition header**<br>[`exhaust_header_n4.glb`](models/exhaust_header/exhaust_header_n4.glb) | 512 | 42 cm × 52 cm × 19 cm | 36.1 KB |
| <img src="previews/exhaust_header/exhaust_header_n5.png" width="110" alt="Long-tube competition header, low poly car part (exhaust header, full build level)"> | Full build<br>`n5` | **Long-tube competition header**<br>[`exhaust_header_n5.glb`](models/exhaust_header/exhaust_header_n5.glb) | 608 | 42 cm × 55 cm × 19 cm | 44.1 KB |

### Exhaust system

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/exhaust_system/exhaust_system_stock.png" width="110" alt="Stock exhaust system, low poly car part (exhaust system, stock level)"> | Stock<br>`stock` | **Stock exhaust system**<br>[`exhaust_system_stock.glb`](models/exhaust_system/exhaust_system_stock.glb) | 144 | 1.00 m × 19 cm × 20 cm | 11.4 KB |
| <img src="previews/exhaust_system/exhaust_system_n1.png" width="110" alt="Sport exhaust (straight-through muffler), low poly car part (exhaust system, street level)"> | Street<br>`n1` | **Sport exhaust (straight-through muffler)**<br>[`exhaust_system_n1.glb`](models/exhaust_system/exhaust_system_n1.glb) | 284 | 1.00 m × 16 cm × 17 cm | 19.0 KB |
| <img src="previews/exhaust_system/exhaust_system_n2.png" width="110" alt="Tuned exhaust system, low poly car part (exhaust system, sport level)"> | Sport<br>`n2` | **Tuned exhaust system**<br>[`exhaust_system_n2.glb`](models/exhaust_system/exhaust_system_n2.glb) | 284 | 1.02 m × 18 cm × 18 cm | 19.0 KB |
| <img src="previews/exhaust_system/exhaust_system_n3.png" width="110" alt="Stainless steel tuned exhaust system, low poly car part (exhaust system, competition level)"> | Competition<br>`n3` | **Stainless steel tuned exhaust system**<br>[`exhaust_system_n3.glb`](models/exhaust_system/exhaust_system_n3.glb) | 364 | 1.04 m × 19 cm × 20 cm | 24.8 KB |
| <img src="previews/exhaust_system/exhaust_system_n4.png" width="110" alt="Competition exhaust system, low poly car part (exhaust system, rally level)"> | Rally<br>`n4` | **Competition exhaust system**<br>[`exhaust_system_n4.glb`](models/exhaust_system/exhaust_system_n4.glb) | 376 | 1.06 m × 24 cm × 21 cm | 31.2 KB |
| <img src="previews/exhaust_system/exhaust_system_n5.png" width="110" alt="Titanium competition exhaust system, low poly car part (exhaust system, full build level)"> | Full build<br>`n5` | **Titanium competition exhaust system**<br>[`exhaust_system_n5.glb`](models/exhaust_system/exhaust_system_n5.glb) | 376 | 1.08 m × 25 cm × 22 cm | 31.2 KB |

## Engine: internal tuning

![Mosaic of the engine: internal tuning parts at every level](docs/engine-internal-tuning.jpg)

### Camshaft

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/camshaft/camshaft_stock.png" width="110" alt="Stock camshaft, low poly car part (camshaft, stock level)"> | Stock<br>`stock` | **Stock camshaft**<br>[`camshaft_stock.glb`](models/camshaft/camshaft_stock.glb) | 704 | 48 cm × 12 cm × 12 cm | 45.7 KB |
| <img src="previews/camshaft/camshaft_n1.png" width="110" alt="Street camshaft (mild profile), low poly car part (camshaft, street level)"> | Street<br>`n1` | **Street camshaft (mild profile)**<br>[`camshaft_n1.glb`](models/camshaft/camshaft_n1.glb) | 704 | 48 cm × 12 cm × 12 cm | 45.7 KB |
| <img src="previews/camshaft/camshaft_n2.png" width="110" alt="Sport camshaft, low poly car part (camshaft, sport level)"> | Sport<br>`n2` | **Sport camshaft**<br>[`camshaft_n2.glb`](models/camshaft/camshaft_n2.glb) | 704 | 48 cm × 12 cm × 12 cm | 45.7 KB |
| <img src="previews/camshaft/camshaft_n3.png" width="110" alt="Aggressive camshaft, low poly car part (camshaft, competition level)"> | Competition<br>`n3` | **Aggressive camshaft**<br>[`camshaft_n3.glb`](models/camshaft/camshaft_n3.glb) | 832 | 49 cm × 12 cm × 12 cm | 55.1 KB |
| <img src="previews/camshaft/camshaft_n4.png" width="110" alt="Competition camshaft, low poly car part (camshaft, rally level)"> | Rally<br>`n4` | **Competition camshaft**<br>[`camshaft_n4.glb`](models/camshaft/camshaft_n4.glb) | 880 | 49 cm × 12 cm × 12 cm | 58.3 KB |
| <img src="previews/camshaft/camshaft_n5.png" width="110" alt="High-duration camshaft, low poly car part (camshaft, full build level)"> | Full build<br>`n5` | **High-duration camshaft**<br>[`camshaft_n5.glb`](models/camshaft/camshaft_n5.glb) | 928 | 49 cm × 12 cm × 12 cm | 61.6 KB |
| <img src="previews/camshaft/camshaft_special.png" width="110" alt="Special series camshaft (prize), low poly car part (camshaft, special level)"> | Special<br>`special` | **Special series camshaft (prize)**<br>[`camshaft_special.glb`](models/camshaft/camshaft_special.glb) | 1,016 | 49 cm × 12 cm × 12 cm | 67.0 KB |

### Flywheel

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/flywheel/flywheel_stock.png" width="110" alt="Stock flywheel, low poly car part (flywheel, stock level)"> | Stock<br>`stock` | **Stock flywheel**<br>[`flywheel_stock.glb`](models/flywheel/flywheel_stock.glb) | 496 | 30 cm × 7 cm × 30 cm | 34.4 KB |
| <img src="previews/flywheel/flywheel_n1.png" width="110" alt="Lightened flywheel, low poly car part (flywheel, street level)"> | Street<br>`n1` | **Lightened flywheel**<br>[`flywheel_n1.glb`](models/flywheel/flywheel_n1.glb) | 624 | 30 cm × 6 cm × 30 cm | 41.7 KB |
| <img src="previews/flywheel/flywheel_n2.png" width="110" alt="Lightweight steel flywheel, low poly car part (flywheel, sport level)"> | Sport<br>`n2` | **Lightweight steel flywheel**<br>[`flywheel_n2.glb`](models/flywheel/flywheel_n2.glb) | 688 | 30 cm × 5 cm × 30 cm | 45.4 KB |
| <img src="previews/flywheel/flywheel_n3.png" width="110" alt="Balanced lightweight steel flywheel, low poly car part (flywheel, competition level)"> | Competition<br>`n3` | **Balanced lightweight steel flywheel**<br>[`flywheel_n3.glb`](models/flywheel/flywheel_n3.glb) | 896 | 30 cm × 5 cm × 30 cm | 59.9 KB |
| <img src="previews/flywheel/flywheel_n4.png" width="110" alt="Chromoly flywheel, low poly car part (flywheel, rally level)"> | Rally<br>`n4` | **Chromoly flywheel**<br>[`flywheel_n4.glb`](models/flywheel/flywheel_n4.glb) | 960 | 30 cm × 4 cm × 30 cm | 63.6 KB |
| <img src="previews/flywheel/flywheel_n5.png" width="110" alt="Aluminum competition flywheel, low poly car part (flywheel, full build level)"> | Full build<br>`n5` | **Aluminum competition flywheel**<br>[`flywheel_n5.glb`](models/flywheel/flywheel_n5.glb) | 960 | 30 cm × 4 cm × 30 cm | 63.6 KB |

### Oil pan

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/oil_pan/oil_pan_stock.png" width="110" alt="Stock oil pan, low poly car part (oil pan, stock level)"> | Stock<br>`stock` | **Stock oil pan**<br>[`oil_pan_stock.glb`](models/oil_pan/oil_pan_stock.glb) | 280 | 50 cm × 15 cm × 30 cm | 22.1 KB |
| <img src="previews/oil_pan/oil_pan_n1.png" width="110" alt="Baffled oil pan, low poly car part (oil pan, street level)"> | Street<br>`n1` | **Baffled oil pan**<br>[`oil_pan_n1.glb`](models/oil_pan/oil_pan_n1.glb) | 280 | 50 cm × 15 cm × 30 cm | 22.1 KB |
| <img src="previews/oil_pan/oil_pan_n2.png" width="110" alt="Finned baffled oil pan, low poly car part (oil pan, sport level)"> | Sport<br>`n2` | **Finned baffled oil pan**<br>[`oil_pan_n2.glb`](models/oil_pan/oil_pan_n2.glb) | 340 | 50 cm × 15 cm × 30 cm | 27.2 KB |
| <img src="previews/oil_pan/oil_pan_n3.png" width="110" alt="Extended oil pan with trap doors, low poly car part (oil pan, competition level)"> | Competition<br>`n3` | **Extended oil pan with trap doors**<br>[`oil_pan_n3.glb`](models/oil_pan/oil_pan_n3.glb) | 352 | 50 cm × 19 cm × 30 cm | 28.3 KB |
| <img src="previews/oil_pan/oil_pan_n4.png" width="110" alt="Competition oil pan with trap doors, low poly car part (oil pan, rally level)"> | Rally<br>`n4` | **Competition oil pan with trap doors**<br>[`oil_pan_n4.glb`](models/oil_pan/oil_pan_n4.glb) | 364 | 50 cm × 19 cm × 30 cm | 29.3 KB |
| <img src="previews/oil_pan/oil_pan_n5.png" width="110" alt="Dry sump oil pan, low poly car part (oil pan, full build level)"> | Full build<br>`n5` | **Dry sump oil pan**<br>[`oil_pan_n5.glb`](models/oil_pan/oil_pan_n5.glb) | 628 | 72 cm × 31 cm × 38 cm | 50.9 KB |

### Radiator

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/radiator/radiator_stock.png" width="110" alt="Stock radiator, low poly car part (radiator, stock level)"> | Stock<br>`stock` | **Stock radiator**<br>[`radiator_stock.glb`](models/radiator/radiator_stock.glb) | 252 | 77 cm × 39 cm × 10 cm | 24.5 KB |
| <img src="previews/radiator/radiator_n1.png" width="110" alt="Aluminum radiator, low poly car part (radiator, street level)"> | Street<br>`n1` | **Aluminum radiator**<br>[`radiator_n1.glb`](models/radiator/radiator_n1.glb) | 252 | 81 cm × 41 cm × 10 cm | 24.5 KB |
| <img src="previews/radiator/radiator_n2.png" width="110" alt="Aluminum radiator with oil cooler, low poly car part (radiator, sport level)"> | Sport<br>`n2` | **Aluminum radiator with oil cooler**<br>[`radiator_n2.glb`](models/radiator/radiator_n2.glb) | 288 | 85 cm × 43 cm × 11 cm | 27.5 KB |
| <img src="previews/radiator/radiator_n3.png" width="110" alt="High-capacity radiator, low poly car part (radiator, competition level)"> | Competition<br>`n3` | **High-capacity radiator**<br>[`radiator_n3.glb`](models/radiator/radiator_n3.glb) | 252 | 89 cm × 45 cm × 11 cm | 25.6 KB |
| <img src="previews/radiator/radiator_n4.png" width="110" alt="High-capacity radiator with oil cooler, low poly car part (radiator, rally level)"> | Rally<br>`n4` | **High-capacity radiator with oil cooler**<br>[`radiator_n4.glb`](models/radiator/radiator_n4.glb) | 288 | 93 cm × 47 cm × 13 cm | 28.6 KB |
| <img src="previews/radiator/radiator_n5.png" width="110" alt="Competition cooling system (dual radiator and electric fan), low poly car part (radiator, full build level)"> | Full build<br>`n5` | **Competition cooling system (dual radiator and electric fan)**<br>[`radiator_n5.glb`](models/radiator/radiator_n5.glb) | 416 | 93 cm × 47 cm × 24 cm | 39.3 KB |

## Engine: electronic fuel injection

![Mosaic of the engine: electronic fuel injection parts at every level](docs/engine-electronic-fuel-injection.jpg)

### Engine control unit

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/engine_control_unit/engine_control_unit_stock.png" width="110" alt="Stock engine control unit, low poly car part (engine control unit, stock level)"> | Stock<br>`stock` | **Stock engine control unit**<br>[`engine_control_unit_stock.glb`](models/engine_control_unit/engine_control_unit_stock.glb) | 148 | 42 cm × 6 cm × 15 cm | 14.2 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n1.png" width="110" alt="Remap (stage 1), low poly car part (engine control unit, street level)"> | Street<br>`n1` | **Remap (stage 1)**<br>[`engine_control_unit_n1.glb`](models/engine_control_unit/engine_control_unit_n1.glb) | 262 | 42 cm × 6 cm × 21 cm | 24.1 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n2.png" width="110" alt="Remap (stage 2), low poly car part (engine control unit, sport level)"> | Sport<br>`n2` | **Remap (stage 2)**<br>[`engine_control_unit_n2.glb`](models/engine_control_unit/engine_control_unit_n2.glb) | 282 | 42 cm × 6 cm × 21 cm | 25.5 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n3.png" width="110" alt="Remap (stage 3), low poly car part (engine control unit, competition level)"> | Competition<br>`n3` | **Remap (stage 3)**<br>[`engine_control_unit_n3.glb`](models/engine_control_unit/engine_control_unit_n3.glb) | 302 | 42 cm × 6 cm × 21 cm | 27.9 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n4.png" width="110" alt="Programmable ECU, low poly car part (engine control unit, rally level)"> | Rally<br>`n4` | **Programmable ECU**<br>[`engine_control_unit_n4.glb`](models/engine_control_unit/engine_control_unit_n4.glb) | 216 | 44 cm × 8 cm × 26 cm | 20.6 KB |
| <img src="previews/engine_control_unit/engine_control_unit_n5.png" width="110" alt="Programmable ECU with launch control, low poly car part (engine control unit, full build level)"> | Full build<br>`n5` | **Programmable ECU with launch control**<br>[`engine_control_unit_n5.glb`](models/engine_control_unit/engine_control_unit_n5.glb) | 342 | 45 cm × 8 cm × 33 cm | 29.6 KB |

## Turbo and supercharger

![Mosaic of the turbo and supercharger parts at every level](docs/turbo-and-supercharger.jpg)

### Turbocharger

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/turbocharger/turbocharger_stock.png" width="110" alt="Stock turbocharger, low poly car part (turbocharger, stock level)"> | Stock<br>`stock` | **Stock turbocharger**<br>[`turbocharger_stock.glb`](models/turbocharger/turbocharger_stock.glb) | 668 | 30 cm × 21 cm × 25 cm | 42.9 KB |
| <img src="previews/turbocharger/turbocharger_n1.png" width="110" alt="Recalibrated turbocharger (more boost), low poly car part (turbocharger, street level)"> | Street<br>`n1` | **Recalibrated turbocharger (more boost)**<br>[`turbocharger_n1.glb`](models/turbocharger/turbocharger_n1.glb) | 668 | 33 cm × 23 cm × 27 cm | 42.9 KB |
| <img src="previews/turbocharger/turbocharger_n2.png" width="110" alt="Larger ball-bearing turbocharger, low poly car part (turbocharger, sport level)"> | Sport<br>`n2` | **Larger ball-bearing turbocharger**<br>[`turbocharger_n2.glb`](models/turbocharger/turbocharger_n2.glb) | 668 | 35 cm × 24 cm × 29 cm | 42.9 KB |
| <img src="previews/turbocharger/turbocharger_n3.png" width="110" alt="High-flow turbocharger, low poly car part (turbocharger, competition level)"> | Competition<br>`n3` | **High-flow turbocharger**<br>[`turbocharger_n3.glb`](models/turbocharger/turbocharger_n3.glb) | 684 | 38 cm × 29 cm × 31 cm | 44.1 KB |
| <img src="previews/turbocharger/turbocharger_n4.png" width="110" alt="High-flow turbocharger with external wastegate, low poly car part (turbocharger, rally level)"> | Rally<br>`n4` | **High-flow turbocharger with external wastegate**<br>[`turbocharger_n4.glb`](models/turbocharger/turbocharger_n4.glb) | 732 | 40 cm × 31 cm × 35 cm | 46.8 KB |
| <img src="previews/turbocharger/turbocharger_n5.png" width="110" alt="Twin-scroll turbocharger, low poly car part (turbocharger, full build level)"> | Full build<br>`n5` | **Twin-scroll turbocharger**<br>[`turbocharger_n5.glb`](models/turbocharger/turbocharger_n5.glb) | 744 | 43 cm × 33 cm × 37 cm | 47.8 KB |

### Intercooler

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/intercooler/intercooler_stock.png" width="110" alt="Stock intercooler, low poly car part (intercooler, stock level)"> | Stock<br>`stock` | **Stock intercooler**<br>[`intercooler_stock.glb`](models/intercooler/intercooler_stock.glb) | 272 | 64 cm × 20 cm × 20 cm | 26.6 KB |
| <img src="previews/intercooler/intercooler_n1.png" width="110" alt="Larger intercooler, low poly car part (intercooler, street level)"> | Street<br>`n1` | **Larger intercooler**<br>[`intercooler_n1.glb`](models/intercooler/intercooler_n1.glb) | 272 | 70 cm × 22 cm × 20 cm | 26.6 KB |
| <img src="previews/intercooler/intercooler_n2.png" width="110" alt="Front-mount intercooler, low poly car part (intercooler, sport level)"> | Sport<br>`n2` | **Front-mount intercooler**<br>[`intercooler_n2.glb`](models/intercooler/intercooler_n2.glb) | 272 | 90 cm × 24 cm × 20 cm | 26.6 KB |
| <img src="previews/intercooler/intercooler_n3.png" width="110" alt="Thick-core front-mount intercooler, low poly car part (intercooler, competition level)"> | Competition<br>`n3` | **Thick-core front-mount intercooler**<br>[`intercooler_n3.glb`](models/intercooler/intercooler_n3.glb) | 272 | 94 cm × 26 cm × 22 cm | 27.7 KB |
| <img src="previews/intercooler/intercooler_n4.png" width="110" alt="Competition front-mount intercooler, low poly car part (intercooler, rally level)"> | Rally<br>`n4` | **Competition front-mount intercooler**<br>[`intercooler_n4.glb`](models/intercooler/intercooler_n4.glb) | 272 | 98 cm × 27 cm × 22 cm | 27.7 KB |
| <img src="previews/intercooler/intercooler_n5.png" width="110" alt="Front-mount intercooler with water spray, low poly car part (intercooler, full build level)"> | Full build<br>`n5` | **Front-mount intercooler with water spray**<br>[`intercooler_n5.glb`](models/intercooler/intercooler_n5.glb) | 456 | 100 cm × 29 cm × 32 cm | 39.5 KB |

### Supercharger

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/supercharger/supercharger_stock.png" width="110" alt="Stock supercharger, low poly car part (supercharger, stock level)"> | Stock<br>`stock` | **Stock supercharger**<br>[`supercharger_stock.glb`](models/supercharger/supercharger_stock.glb) | 164 | 41 cm × 12 cm × 22 cm | 14.5 KB |
| <img src="previews/supercharger/supercharger_n1.png" width="110" alt="Low-pressure lobe supercharger, low poly car part (supercharger, street level)"> | Street<br>`n1` | **Low-pressure lobe supercharger**<br>[`supercharger_n1.glb`](models/supercharger/supercharger_n1.glb) | 248 | 38 cm × 21 cm × 18 cm | 19.9 KB |
| <img src="previews/supercharger/supercharger_n2.png" width="110" alt="Lobe supercharger, low poly car part (supercharger, sport level)"> | Sport<br>`n2` | **Lobe supercharger**<br>[`supercharger_n2.glb`](models/supercharger/supercharger_n2.glb) | 260 | 42 cm × 21 cm × 18 cm | 20.9 KB |
| <img src="previews/supercharger/supercharger_n3.png" width="110" alt="Lobe supercharger with intercooler, low poly car part (supercharger, competition level)"> | Competition<br>`n3` | **Lobe supercharger with intercooler**<br>[`supercharger_n3.glb`](models/supercharger/supercharger_n3.glb) | 312 | 46 cm × 28 cm × 22 cm | 29.9 KB |
| <img src="previews/supercharger/supercharger_n4.png" width="110" alt="Screw supercharger, low poly car part (supercharger, rally level)"> | Rally<br>`n4` | **Screw supercharger**<br>[`supercharger_n4.glb`](models/supercharger/supercharger_n4.glb) | 468 | 50 cm × 22 cm × 20 cm | 29.6 KB |
| <img src="previews/supercharger/supercharger_n5.png" width="110" alt="Screw supercharger with intercooler, low poly car part (supercharger, full build level)"> | Full build<br>`n5` | **Screw supercharger with intercooler**<br>[`supercharger_n5.glb`](models/supercharger/supercharger_n5.glb) | 508 | 50 cm × 29 cm × 23 cm | 36.6 KB |

## Transmission

![Mosaic of the transmission parts at every level](docs/transmission.jpg)

### Clutch

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/clutch/clutch_stock.png" width="110" alt="Stock clutch, low poly car part (clutch, stock level)"> | Stock<br>`stock` | **Stock clutch**<br>[`clutch_stock.glb`](models/clutch/clutch_stock.glb) | 584 | 25 cm × 8 cm × 25 cm | 43.0 KB |
| <img src="previews/clutch/clutch_n1.png" width="110" alt="Reinforced clutch (organic disc), low poly car part (clutch, street level)"> | Street<br>`n1` | **Reinforced clutch (organic disc)**<br>[`clutch_n1.glb`](models/clutch/clutch_n1.glb) | 632 | 25 cm × 8 cm × 25 cm | 46.2 KB |
| <img src="previews/clutch/clutch_n2.png" width="110" alt="Reinforced pressure plate clutch, low poly car part (clutch, sport level)"> | Sport<br>`n2` | **Reinforced pressure plate clutch**<br>[`clutch_n2.glb`](models/clutch/clutch_n2.glb) | 632 | 25 cm × 8 cm × 25 cm | 46.2 KB |
| <img src="previews/clutch/clutch_n3.png" width="110" alt="Cerametallic clutch, low poly car part (clutch, competition level)"> | Competition<br>`n3` | **Cerametallic clutch**<br>[`clutch_n3.glb`](models/clutch/clutch_n3.glb) | 688 | 25 cm × 8 cm × 25 cm | 52.5 KB |
| <img src="previews/clutch/clutch_n4.png" width="110" alt="Twin-disc cerametallic clutch, low poly car part (clutch, rally level)"> | Rally<br>`n4` | **Twin-disc cerametallic clutch**<br>[`clutch_n4.glb`](models/clutch/clutch_n4.glb) | 952 | 25 cm × 9 cm × 25 cm | 70.7 KB |
| <img src="previews/clutch/clutch_n5.png" width="110" alt="Competition multi-plate clutch, low poly car part (clutch, full build level)"> | Full build<br>`n5` | **Competition multi-plate clutch**<br>[`clutch_n5.glb`](models/clutch/clutch_n5.glb) | 1,480 | 20 cm × 12 cm × 20 cm | 107.1 KB |

### Gearbox

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/gearbox/gearbox_stock.png" width="110" alt="Stock gearbox, low poly car part (gearbox, stock level)"> | Stock<br>`stock` | **Stock gearbox**<br>[`gearbox_stock.glb`](models/gearbox/gearbox_stock.glb) | 276 | 57 cm × 58 cm × 35 cm | 24.1 KB |
| <img src="previews/gearbox/gearbox_n1.png" width="110" alt="Gearbox with shorter ratios, low poly car part (gearbox, street level)"> | Street<br>`n1` | **Gearbox with shorter ratios**<br>[`gearbox_n1.glb`](models/gearbox/gearbox_n1.glb) | 288 | 57 cm × 55 cm × 35 cm | 25.1 KB |
| <img src="previews/gearbox/gearbox_n2.png" width="110" alt="Close-ratio gearbox, low poly car part (gearbox, sport level)"> | Sport<br>`n2` | **Close-ratio gearbox**<br>[`gearbox_n2.glb`](models/gearbox/gearbox_n2.glb) | 288 | 57 cm × 52 cm × 35 cm | 25.1 KB |
| <img src="previews/gearbox/gearbox_n3.png" width="110" alt="Straight-cut gearbox, low poly car part (gearbox, competition level)"> | Competition<br>`n3` | **Straight-cut gearbox**<br>[`gearbox_n3.glb`](models/gearbox/gearbox_n3.glb) | 432 | 57 cm × 49 cm × 35 cm | 35.5 KB |
| <img src="previews/gearbox/gearbox_n4.png" width="110" alt="Straight-cut sequential gearbox, low poly car part (gearbox, rally level)"> | Rally<br>`n4` | **Straight-cut sequential gearbox**<br>[`gearbox_n4.glb`](models/gearbox/gearbox_n4.glb) | 494 | 57 cm × 62 cm × 35 cm | 36.6 KB |
| <img src="previews/gearbox/gearbox_n5.png" width="110" alt="Sequential gearbox with paddle shifters, low poly car part (gearbox, full build level)"> | Full build<br>`n5` | **Sequential gearbox with paddle shifters**<br>[`gearbox_n5.glb`](models/gearbox/gearbox_n5.glb) | 542 | 61 cm × 62 cm × 38 cm | 43.4 KB |
| <img src="previews/gearbox/gearbox_special.png" width="110" alt="Reinforced quick-shift gearbox (prize), low poly car part (gearbox, special level)"> | Special<br>`special` | **Reinforced quick-shift gearbox (prize)**<br>[`gearbox_special.glb`](models/gearbox/gearbox_special.glb) | 542 | 61 cm × 62 cm × 38 cm | 43.5 KB |

### Differential

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/differential/differential_stock.png" width="110" alt="Stock differential, low poly car part (differential, stock level)"> | Stock<br>`stock` | **Stock differential**<br>[`differential_stock.glb`](models/differential/differential_stock.glb) | 584 | 59 cm × 24 cm × 29 cm | 37.4 KB |
| <img src="previews/differential/differential_n1.png" width="110" alt="Viscous limited-slip differential, low poly car part (differential, street level)"> | Street<br>`n1` | **Viscous limited-slip differential**<br>[`differential_n1.glb`](models/differential/differential_n1.glb) | 584 | 59 cm × 24 cm × 29 cm | 37.4 KB |
| <img src="previews/differential/differential_n2.png" width="110" alt="1-way mechanical limited-slip differential, low poly car part (differential, sport level)"> | Sport<br>`n2` | **1-way mechanical limited-slip differential**<br>[`differential_n2.glb`](models/differential/differential_n2.glb) | 620 | 59 cm × 24 cm × 30 cm | 40.4 KB |
| <img src="previews/differential/differential_n3.png" width="110" alt="1.5-way mechanical limited-slip differential, low poly car part (differential, competition level)"> | Competition<br>`n3` | **1.5-way mechanical limited-slip differential**<br>[`differential_n3.glb`](models/differential/differential_n3.glb) | 632 | 59 cm × 24 cm × 30 cm | 41.4 KB |
| <img src="previews/differential/differential_n4.png" width="110" alt="2-way limited-slip differential, low poly car part (differential, rally level)"> | Rally<br>`n4` | **2-way limited-slip differential**<br>[`differential_n4.glb`](models/differential/differential_n4.glb) | 644 | 59 cm × 24 cm × 30 cm | 44.2 KB |
| <img src="previews/differential/differential_n5.png" width="110" alt="2-way limited-slip differential with adjustable ramps, low poly car part (differential, full build level)"> | Full build<br>`n5` | **2-way limited-slip differential with adjustable ramps**<br>[`differential_n5.glb`](models/differential/differential_n5.glb) | 688 | 59 cm × 25 cm × 33 cm | 47.0 KB |

### Driveshafts and CV joints

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_stock.png" width="110" alt="Stock driveshafts and CV joints, low poly car part (driveshafts and cv joints, stock level)"> | Stock<br>`stock` | **Stock driveshafts and CV joints**<br>[`driveshafts_cv_joints_stock.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_stock.glb) | 616 | 94 cm × 12 cm × 12 cm | 45.1 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n1.png" width="110" alt="Reinforced CV joints, low poly car part (driveshafts and cv joints, street level)"> | Street<br>`n1` | **Reinforced CV joints**<br>[`driveshafts_cv_joints_n1.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n1.glb) | 616 | 94 cm × 12 cm × 12 cm | 45.1 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n2.png" width="110" alt="Reinforced driveshafts, low poly car part (driveshafts and cv joints, sport level)"> | Sport<br>`n2` | **Reinforced driveshafts**<br>[`driveshafts_cv_joints_n2.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n2.glb) | 616 | 94 cm × 12 cm × 12 cm | 45.1 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n3.png" width="110" alt="Treated driveshafts with reinforced CV joints, low poly car part (driveshafts and cv joints, competition level)"> | Competition<br>`n3` | **Treated driveshafts with reinforced CV joints**<br>[`driveshafts_cv_joints_n3.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n3.glb) | 680 | 94 cm × 12 cm × 12 cm | 49.9 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n4.png" width="110" alt="Chromoly driveshafts, low poly car part (driveshafts and cv joints, rally level)"> | Rally<br>`n4` | **Chromoly driveshafts**<br>[`driveshafts_cv_joints_n4.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n4.glb) | 680 | 94 cm × 12 cm × 12 cm | 49.9 KB |
| <img src="previews/driveshafts_cv_joints/driveshafts_cv_joints_n5.png" width="110" alt="Competition driveshafts with rally CV joints, low poly car part (driveshafts and cv joints, full build level)"> | Full build<br>`n5` | **Competition driveshafts with rally CV joints**<br>[`driveshafts_cv_joints_n5.glb`](models/driveshafts_cv_joints/driveshafts_cv_joints_n5.glb) | 680 | 94 cm × 12 cm × 12 cm | 49.9 KB |

## Suspension and chassis

![Mosaic of the suspension and chassis parts at every level](docs/suspension-and-chassis.jpg)

### Springs

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/springs/springs_stock.png" width="110" alt="Stock springs, low poly car part (springs, stock level)"> | Stock<br>`stock` | **Stock springs**<br>[`springs_stock.glb`](models/springs/springs_stock.glb) | 566 | 15 cm × 26 cm × 15 cm | 36.6 KB |
| <img src="previews/springs/springs_n1.png" width="110" alt="Sport springs, low poly car part (springs, street level)"> | Street<br>`n1` | **Sport springs**<br>[`springs_n1.glb`](models/springs/springs_n1.glb) | 566 | 15 cm × 24 cm × 15 cm | 36.6 KB |
| <img src="previews/springs/springs_n2.png" width="110" alt="Competition springs, low poly car part (springs, sport level)"> | Sport<br>`n2` | **Competition springs**<br>[`springs_n2.glb`](models/springs/springs_n2.glb) | 606 | 15 cm × 24 cm × 15 cm | 38.7 KB |
| <img src="previews/springs/springs_n3.png" width="110" alt="Rally springs, low poly car part (springs, competition level)"> | Competition<br>`n3` | **Rally springs**<br>[`springs_n3.glb`](models/springs/springs_n3.glb) | 646 | 15 cm × 26 cm × 15 cm | 41.0 KB |
| <img src="previews/springs/springs_n4.png" width="110" alt="Long-travel rally springs, low poly car part (springs, rally level)"> | Rally<br>`n4` | **Long-travel rally springs**<br>[`springs_n4.glb`](models/springs/springs_n4.glb) | 932 | 15 cm × 36 cm × 15 cm | 57.4 KB |
| <img src="previews/springs/springs_n5.png" width="110" alt="Progressive rally springs, low poly car part (springs, full build level)"> | Full build<br>`n5` | **Progressive rally springs**<br>[`springs_n5.glb`](models/springs/springs_n5.glb) | 1,012 | 15 cm × 38 cm × 15 cm | 61.9 KB |

### Shock absorbers

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/shock_absorbers/shock_absorbers_stock.png" width="110" alt="Stock shock absorbers, low poly car part (shock absorbers, stock level)"> | Stock<br>`stock` | **Stock shock absorbers**<br>[`shock_absorbers_stock.glb`](models/shock_absorbers/shock_absorbers_stock.glb) | 180 | 5 cm × 53 cm × 5 cm | 19.7 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n1.png" width="110" alt="Pressurized shock absorbers, low poly car part (shock absorbers, street level)"> | Street<br>`n1` | **Pressurized shock absorbers**<br>[`shock_absorbers_n1.glb`](models/shock_absorbers/shock_absorbers_n1.glb) | 220 | 6 cm × 53 cm × 6 cm | 21.9 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n2.png" width="110" alt="1-way adjustable shock absorbers, low poly car part (shock absorbers, sport level)"> | Sport<br>`n2` | **1-way adjustable shock absorbers**<br>[`shock_absorbers_n2.glb`](models/shock_absorbers/shock_absorbers_n2.glb) | 252 | 7 cm × 53 cm × 8 cm | 23.8 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n3.png" width="110" alt="2-way shock absorbers, low poly car part (shock absorbers, competition level)"> | Competition<br>`n3` | **2-way shock absorbers**<br>[`shock_absorbers_n3.glb`](models/shock_absorbers/shock_absorbers_n3.glb) | 284 | 7 cm × 53 cm × 9 cm | 24.5 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n4.png" width="110" alt="2-way shock absorbers with reservoir, low poly car part (shock absorbers, rally level)"> | Rally<br>`n4` | **2-way shock absorbers with reservoir**<br>[`shock_absorbers_n4.glb`](models/shock_absorbers/shock_absorbers_n4.glb) | 336 | 12 cm × 53 cm × 9 cm | 27.7 KB |
| <img src="previews/shock_absorbers/shock_absorbers_n5.png" width="110" alt="3-way rally shock absorbers, low poly car part (shock absorbers, full build level)"> | Full build<br>`n5` | **3-way rally shock absorbers**<br>[`shock_absorbers_n5.glb`](models/shock_absorbers/shock_absorbers_n5.glb) | 432 | 22 cm × 53 cm × 13 cm | 34.4 KB |
| <img src="previews/shock_absorbers/shock_absorbers_special.png" width="110" alt="Shock absorbers with custom valving (prize), low poly car part (shock absorbers, special level)"> | Special<br>`special` | **Shock absorbers with custom valving (prize)**<br>[`shock_absorbers_special.glb`](models/shock_absorbers/shock_absorbers_special.glb) | 432 | 22 cm × 53 cm × 13 cm | 34.4 KB |

### Anti-roll bars

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/anti_roll_bars/anti_roll_bars_stock.png" width="110" alt="Stock anti-roll bars, low poly car part (anti-roll bars, stock level)"> | Stock<br>`stock` | **Stock anti-roll bars**<br>[`anti_roll_bars_stock.glb`](models/anti_roll_bars/anti_roll_bars_stock.glb) | 284 | 65 cm × 20 cm × 26 cm | 24.2 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n1.png" width="110" alt="Thicker bars, low poly car part (anti-roll bars, street level)"> | Street<br>`n1` | **Thicker bars**<br>[`anti_roll_bars_n1.glb`](models/anti_roll_bars/anti_roll_bars_n1.glb) | 284 | 65 cm × 20 cm × 26 cm | 24.2 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n2.png" width="110" alt="Adjustable bars, low poly car part (anti-roll bars, sport level)"> | Sport<br>`n2` | **Adjustable bars**<br>[`anti_roll_bars_n2.glb`](models/anti_roll_bars/anti_roll_bars_n2.glb) | 452 | 65 cm × 20 cm × 27 cm | 35.9 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n3.png" width="110" alt="Tubular adjustable bars, low poly car part (anti-roll bars, competition level)"> | Competition<br>`n3` | **Tubular adjustable bars**<br>[`anti_roll_bars_n3.glb`](models/anti_roll_bars/anti_roll_bars_n3.glb) | 452 | 65 cm × 20 cm × 27 cm | 37.0 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n4.png" width="110" alt="Tubular bars with competition bushings, low poly car part (anti-roll bars, rally level)"> | Rally<br>`n4` | **Tubular bars with competition bushings**<br>[`anti_roll_bars_n4.glb`](models/anti_roll_bars/anti_roll_bars_n4.glb) | 452 | 65 cm × 20 cm × 27 cm | 33.3 KB |
| <img src="previews/anti_roll_bars/anti_roll_bars_n5.png" width="110" alt="Quick-adjust bars, low poly car part (anti-roll bars, full build level)"> | Full build<br>`n5` | **Quick-adjust bars**<br>[`anti_roll_bars_n5.glb`](models/anti_roll_bars/anti_roll_bars_n5.glb) | 516 | 68 cm × 20 cm × 27 cm | 37.0 KB |

### Skid plate

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/skid_plate/skid_plate_stock.png" width="110" alt="Stock skid plate, low poly car part (skid plate, stock level)"> | Stock<br>`stock` | **Stock skid plate**<br>[`skid_plate_stock.glb`](models/skid_plate/skid_plate_stock.glb) | 180 | 70 cm × 16 cm × 83 cm | 17.7 KB |
| <img src="previews/skid_plate/skid_plate_n1.png" width="110" alt="Steel skid plate, low poly car part (skid plate, street level)"> | Street<br>`n1` | **Steel skid plate**<br>[`skid_plate_n1.glb`](models/skid_plate/skid_plate_n1.glb) | 244 | 70 cm × 16 cm × 83 cm | 21.3 KB |
| <img src="previews/skid_plate/skid_plate_n2.png" width="110" alt="Thick steel skid plate, low poly car part (skid plate, sport level)"> | Sport<br>`n2` | **Thick steel skid plate**<br>[`skid_plate_n2.glb`](models/skid_plate/skid_plate_n2.glb) | 244 | 70 cm × 16 cm × 83 cm | 21.3 KB |
| <img src="previews/skid_plate/skid_plate_n3.png" width="110" alt="Aluminum skid plate, low poly car part (skid plate, competition level)"> | Competition<br>`n3` | **Aluminum skid plate**<br>[`skid_plate_n3.glb`](models/skid_plate/skid_plate_n3.glb) | 308 | 70 cm × 16 cm × 83 cm | 26.1 KB |
| <img src="previews/skid_plate/skid_plate_n4.png" width="110" alt="Thick aluminum skid plate, low poly car part (skid plate, rally level)"> | Rally<br>`n4` | **Thick aluminum skid plate**<br>[`skid_plate_n4.glb`](models/skid_plate/skid_plate_n4.glb) | 332 | 70 cm × 16 cm × 83 cm | 28.1 KB |
| <img src="previews/skid_plate/skid_plate_n5.png" width="110" alt="Composite skid plate, low poly car part (skid plate, full build level)"> | Full build<br>`n5` | **Composite skid plate**<br>[`skid_plate_n5.glb`](models/skid_plate/skid_plate_n5.glb) | 396 | 70 cm × 16 cm × 83 cm | 33.5 KB |

### Roll cage

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/roll_cage/roll_cage_stock.png" width="110" alt="Stock roll cage, low poly car part (roll cage, stock level)"> | Stock<br>`stock` | **Stock roll cage**<br>[`roll_cage_stock.glb`](models/roll_cage/roll_cage_stock.glb) | 68 | 1.26 m × 1.08 m × 19 cm | 13.2 KB |
| <img src="previews/roll_cage/roll_cage_n1.png" width="110" alt="Bolt-in roll bar, low poly car part (roll cage, street level)"> | Street<br>`n1` | **Bolt-in roll bar**<br>[`roll_cage_n1.glb`](models/roll_cage/roll_cage_n1.glb) | 564 | 1.30 m × 1.08 m × 1.00 m | 41.6 KB |
| <img src="previews/roll_cage/roll_cage_n2.png" width="110" alt="Bolt-in 4-point cage, low poly car part (roll cage, sport level)"> | Sport<br>`n2` | **Bolt-in 4-point cage**<br>[`roll_cage_n2.glb`](models/roll_cage/roll_cage_n2.glb) | 584 | 1.30 m × 1.08 m × 1.00 m | 43.1 KB |
| <img src="previews/roll_cage/roll_cage_n3.png" width="110" alt="Bolt-in 6-point cage, low poly car part (roll cage, competition level)"> | Competition<br>`n3` | **Bolt-in 6-point cage**<br>[`roll_cage_n3.glb`](models/roll_cage/roll_cage_n3.glb) | 908 | 1.30 m × 1.09 m × 2.30 m | 65.2 KB |
| <img src="previews/roll_cage/roll_cage_n4.png" width="110" alt="Welded multi-point cage, low poly car part (roll cage, rally level)"> | Rally<br>`n4` | **Welded multi-point cage**<br>[`roll_cage_n4.glb`](models/roll_cage/roll_cage_n4.glb) | 452 | 1.30 m × 1.09 m × 2.30 m | 35.4 KB |
| <img src="previews/roll_cage/roll_cage_n5.png" width="110" alt="Integrated chromoly cage, low poly car part (roll cage, full build level)"> | Full build<br>`n5` | **Integrated chromoly cage**<br>[`roll_cage_n5.glb`](models/roll_cage/roll_cage_n5.glb) | 596 | 1.30 m × 1.09 m × 2.30 m | 44.2 KB |

### Weight reduction kit

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/weight_reduction_kit/weight_reduction_kit_stock.png" width="110" alt="Stock weight reduction kit, low poly car part (weight reduction kit, stock level)"> | Stock<br>`stock` | **Stock weight reduction kit**<br>[`weight_reduction_kit_stock.glb`](models/weight_reduction_kit/weight_reduction_kit_stock.glb) | 148 | 1.00 m × 97 cm × 73 cm | 15.1 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n1.png" width="110" alt="Stripped interior, low poly car part (weight reduction kit, street level)"> | Street<br>`n1` | **Stripped interior**<br>[`weight_reduction_kit_n1.glb`](models/weight_reduction_kit/weight_reduction_kit_n1.glb) | 136 | 1.00 m × 97 cm × 73 cm | 14.0 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n2.png" width="110" alt="Rear seat and trim removed, low poly car part (weight reduction kit, sport level)"> | Sport<br>`n2` | **Rear seat and trim removed**<br>[`weight_reduction_kit_n2.glb`](models/weight_reduction_kit/weight_reduction_kit_n2.glb) | 144 | 1.00 m × 97 cm × 73 cm | 14.7 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n3.png" width="110" alt="Fiber panels, low poly car part (weight reduction kit, competition level)"> | Competition<br>`n3` | **Fiber panels**<br>[`weight_reduction_kit_n3.glb`](models/weight_reduction_kit/weight_reduction_kit_n3.glb) | 204 | 1.00 m × 97 cm × 73 cm | 20.6 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n4.png" width="110" alt="Polycarbonate windows, low poly car part (weight reduction kit, rally level)"> | Rally<br>`n4` | **Polycarbonate windows**<br>[`weight_reduction_kit_n4.glb`](models/weight_reduction_kit/weight_reduction_kit_n4.glb) | 272 | 1.00 m × 97 cm × 73 cm | 25.4 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_n5.png" width="110" alt="Complete lightweight shell, low poly car part (weight reduction kit, full build level)"> | Full build<br>`n5` | **Complete lightweight shell**<br>[`weight_reduction_kit_n5.glb`](models/weight_reduction_kit/weight_reduction_kit_n5.glb) | 412 | 1.00 m × 97 cm × 73 cm | 34.8 KB |
| <img src="previews/weight_reduction_kit/weight_reduction_kit_special.png" width="110" alt="Weight reduction with reinforcement in the right places (prize), low poly car part (weight reduction kit, special level)"> | Special<br>`special` | **Weight reduction with reinforcement in the right places (prize)**<br>[`weight_reduction_kit_special.glb`](models/weight_reduction_kit/weight_reduction_kit_special.glb) | 412 | 1.00 m × 97 cm × 73 cm | 34.8 KB |

## Brakes

![Mosaic of the brakes parts at every level](docs/brakes.jpg)

### Brake pads

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/brake_pads/brake_pads_stock.png" width="110" alt="Stock brake pads, low poly car part (brake pads, stock level)"> | Stock<br>`stock` | **Stock brake pads**<br>[`brake_pads_stock.glb`](models/brake_pads/brake_pads_stock.glb) | 128 | 19 cm × 6 cm × 9 cm | 14.2 KB |
| <img src="previews/brake_pads/brake_pads_n1.png" width="110" alt="High-friction pads, low poly car part (brake pads, street level)"> | Street<br>`n1` | **High-friction pads**<br>[`brake_pads_n1.glb`](models/brake_pads/brake_pads_n1.glb) | 128 | 19 cm × 6 cm × 9 cm | 14.2 KB |
| <img src="previews/brake_pads/brake_pads_n2.png" width="110" alt="Sport pads, low poly car part (brake pads, sport level)"> | Sport<br>`n2` | **Sport pads**<br>[`brake_pads_n2.glb`](models/brake_pads/brake_pads_n2.glb) | 128 | 19 cm × 6 cm × 10 cm | 14.2 KB |
| <img src="previews/brake_pads/brake_pads_n3.png" width="110" alt="Competition pads, low poly car part (brake pads, competition level)"> | Competition<br>`n3` | **Competition pads**<br>[`brake_pads_n3.glb`](models/brake_pads/brake_pads_n3.glb) | 152 | 19 cm × 6 cm × 10 cm | 17.3 KB |
| <img src="previews/brake_pads/brake_pads_n4.png" width="110" alt="Competition gravel pads, low poly car part (brake pads, rally level)"> | Rally<br>`n4` | **Competition gravel pads**<br>[`brake_pads_n4.glb`](models/brake_pads/brake_pads_n4.glb) | 200 | 19 cm × 6 cm × 11 cm | 21.4 KB |
| <img src="previews/brake_pads/brake_pads_n5.png" width="110" alt="Rally pads (bite when cold), low poly car part (brake pads, full build level)"> | Full build<br>`n5` | **Rally pads (bite when cold)**<br>[`brake_pads_n5.glb`](models/brake_pads/brake_pads_n5.glb) | 172 | 24 cm × 13 cm × 11 cm | 18.9 KB |

### Brake discs and calipers

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/brake_discs_calipers/brake_discs_calipers_stock.png" width="110" alt="Stock discs and calipers, low poly car part (brake discs and calipers, stock level)"> | Stock<br>`stock` | **Stock discs and calipers**<br>[`brake_discs_calipers_stock.glb`](models/brake_discs_calipers/brake_discs_calipers_stock.glb) | 336 | 9 cm × 28 cm × 26 cm | 23.7 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n1.png" width="110" alt="Slotted discs, low poly car part (brake discs and calipers, street level)"> | Street<br>`n1` | **Slotted discs**<br>[`brake_discs_calipers_n1.glb`](models/brake_discs_calipers/brake_discs_calipers_n1.glb) | 408 | 9 cm × 30 cm × 28 cm | 29.7 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n2.png" width="110" alt="Larger vented discs, low poly car part (brake discs and calipers, sport level)"> | Sport<br>`n2` | **Larger vented discs**<br>[`brake_discs_calipers_n2.glb`](models/brake_discs_calipers/brake_discs_calipers_n2.glb) | 568 | 11 cm × 32 cm × 30 cm | 37.7 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n3.png" width="110" alt="Vented discs with 4-piston caliper, low poly car part (brake discs and calipers, competition level)"> | Competition<br>`n3` | **Vented discs with 4-piston caliper**<br>[`brake_discs_calipers_n3.glb`](models/brake_discs_calipers/brake_discs_calipers_n3.glb) | 604 | 11 cm × 35 cm × 33 cm | 41.4 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n4.png" width="110" alt="Floating discs with 4-piston caliper, low poly car part (brake discs and calipers, rally level)"> | Rally<br>`n4` | **Floating discs with 4-piston caliper**<br>[`brake_discs_calipers_n4.glb`](models/brake_discs_calipers/brake_discs_calipers_n4.glb) | 844 | 11 cm × 38 cm × 35 cm | 57.7 KB |
| <img src="previews/brake_discs_calipers/brake_discs_calipers_n5.png" width="110" alt="Floating discs with 6-piston caliper, low poly car part (brake discs and calipers, full build level)"> | Full build<br>`n5` | **Floating discs with 6-piston caliper**<br>[`brake_discs_calipers_n5.glb`](models/brake_discs_calipers/brake_discs_calipers_n5.glb) | 844 | 11 cm × 41 cm × 38 cm | 57.7 KB |

### Brake bias

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/brake_bias/brake_bias_stock.png" width="110" alt="Stock brake bias, low poly car part (brake bias, stock level)"> | Stock<br>`stock` | **Stock brake bias**<br>[`brake_bias_stock.glb`](models/brake_bias/brake_bias_stock.glb) | 96 | 30 cm × 7 cm × 20 cm | 11.7 KB |
| <img src="previews/brake_bias/brake_bias_n1.png" width="110" alt="Proportioning valve on the floor, low poly car part (brake bias, street level)"> | Street<br>`n1` | **Proportioning valve on the floor**<br>[`brake_bias_n1.glb`](models/brake_bias/brake_bias_n1.glb) | 136 | 30 cm × 7 cm × 20 cm | 13.9 KB |
| <img src="previews/brake_bias/brake_bias_n2.png" width="110" alt="Proportioning valve on the dash, low poly car part (brake bias, sport level)"> | Sport<br>`n2` | **Proportioning valve on the dash**<br>[`brake_bias_n2.glb`](models/brake_bias/brake_bias_n2.glb) | 142 | 23 cm × 12 cm × 22 cm | 12.8 KB |
| <img src="previews/brake_bias/brake_bias_n3.png" width="110" alt="Pedal box with balance bar, low poly car part (brake bias, competition level)"> | Competition<br>`n3` | **Pedal box with balance bar**<br>[`brake_bias_n3.glb`](models/brake_bias/brake_bias_n3.glb) | 260 | 34 cm × 34 cm × 33 cm | 22.0 KB |
| <img src="previews/brake_bias/brake_bias_n4.png" width="110" alt="Competition pedal box, low poly car part (brake bias, rally level)"> | Rally<br>`n4` | **Competition pedal box**<br>[`brake_bias_n4.glb`](models/brake_bias/brake_bias_n4.glb) | 260 | 34 cm × 34 cm × 33 cm | 22.0 KB |
| <img src="previews/brake_bias/brake_bias_n5.png" width="110" alt="Competition pedal box with dash-mounted adjustment, low poly car part (brake bias, full build level)"> | Full build<br>`n5` | **Competition pedal box with dash-mounted adjustment**<br>[`brake_bias_n5.glb`](models/brake_bias/brake_bias_n5.glb) | 332 | 43 cm × 38 cm × 37 cm | 28.2 KB |

### Handbrake

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/handbrake/handbrake_stock.png" width="110" alt="Stock handbrake, low poly car part (handbrake, stock level)"> | Stock<br>`stock` | **Stock handbrake**<br>[`handbrake_stock.glb`](models/handbrake/handbrake_stock.glb) | 184 | 13 cm × 17 cm × 78 cm | 19.0 KB |
| <img src="previews/handbrake/handbrake_n1.png" width="110" alt="Reinforced handbrake, low poly car part (handbrake, street level)"> | Street<br>`n1` | **Reinforced handbrake**<br>[`handbrake_n1.glb`](models/handbrake/handbrake_n1.glb) | 184 | 13 cm × 17 cm × 78 cm | 18.9 KB |
| <img src="previews/handbrake/handbrake_n2.png" width="110" alt="Handbrake with competition cable, low poly car part (handbrake, sport level)"> | Sport<br>`n2` | **Handbrake with competition cable**<br>[`handbrake_n2.glb`](models/handbrake/handbrake_n2.glb) | 184 | 13 cm × 17 cm × 78 cm | 18.9 KB |
| <img src="previews/handbrake/handbrake_n3.png" width="110" alt="Hydraulic handbrake (vertical lever), low poly car part (handbrake, competition level)"> | Competition<br>`n3` | **Hydraulic handbrake (vertical lever)**<br>[`handbrake_n3.glb`](models/handbrake/handbrake_n3.glb) | 242 | 20 cm × 46 cm × 52 cm | 19.6 KB |
| <img src="previews/handbrake/handbrake_n4.png" width="110" alt="Competition hydraulic handbrake, low poly car part (handbrake, rally level)"> | Rally<br>`n4` | **Competition hydraulic handbrake**<br>[`handbrake_n4.glb`](models/handbrake/handbrake_n4.glb) | 274 | 20 cm × 50 cm × 52 cm | 21.4 KB |
| <img src="previews/handbrake/handbrake_n5.png" width="110" alt="Hydraulic handbrake with center differential disconnect, low poly car part (handbrake, full build level)"> | Full build<br>`n5` | **Hydraulic handbrake with center differential disconnect**<br>[`handbrake_n5.glb`](models/handbrake/handbrake_n5.glb) | 326 | 20 cm × 56 cm × 53 cm | 24.8 KB |

## Bodywork and aerodynamics

![Mosaic of the bodywork and aerodynamics parts at every level](docs/bodywork-and-aerodynamics.jpg)

### Rear wing

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/rear_wing/rear_wing_stock.png" width="110" alt="Stock rear wing, low poly car part (rear wing, stock level)"> | Stock<br>`stock` | **Stock rear wing**<br>[`rear_wing_stock.glb`](models/rear_wing/rear_wing_stock.glb) | 24 | 1.00 m × 9 cm × 32 cm | 6.1 KB |
| <img src="previews/rear_wing/rear_wing_n1.png" width="110" alt="Roof spoiler, low poly car part (rear wing, street level)"> | Street<br>`n1` | **Roof spoiler**<br>[`rear_wing_n1.glb`](models/rear_wing/rear_wing_n1.glb) | 48 | 1.05 m × 12 cm × 39 cm | 10.9 KB |
| <img src="previews/rear_wing/rear_wing_n2.png" width="110" alt="Extended roof spoiler, low poly car part (rear wing, sport level)"> | Sport<br>`n2` | **Extended roof spoiler**<br>[`rear_wing_n2.glb`](models/rear_wing/rear_wing_n2.glb) | 72 | 1.15 m × 15 cm × 43 cm | 12.9 KB |
| <img src="previews/rear_wing/rear_wing_n3.png" width="110" alt="Adjustable rear wing, low poly car part (rear wing, competition level)"> | Competition<br>`n3` | **Adjustable rear wing**<br>[`rear_wing_n3.glb`](models/rear_wing/rear_wing_n3.glb) | 208 | 1.21 m × 30 cm × 32 cm | 20.6 KB |
| <img src="previews/rear_wing/rear_wing_n4.png" width="110" alt="Competition rear wing, low poly car part (rear wing, rally level)"> | Rally<br>`n4` | **Competition rear wing**<br>[`rear_wing_n4.glb`](models/rear_wing/rear_wing_n4.glb) | 100 | 1.31 m × 34 cm × 36 cm | 14.0 KB |
| <img src="previews/rear_wing/rear_wing_n5.png" width="110" alt="Carbon competition rear wing, low poly car part (rear wing, full build level)"> | Full build<br>`n5` | **Carbon competition rear wing**<br>[`rear_wing_n5.glb`](models/rear_wing/rear_wing_n5.glb) | 100 | 1.37 m × 38 cm × 38 cm | 14.0 KB |

### Front bumper

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/front_bumper/front_bumper_stock.png" width="110" alt="Stock front bumper, low poly car part (front bumper, stock level)"> | Stock<br>`stock` | **Stock front bumper**<br>[`front_bumper_stock.glb`](models/front_bumper/front_bumper_stock.glb) | 56 | 1.60 m × 42 cm × 18 cm | 8.5 KB |
| <img src="previews/front_bumper/front_bumper_n1.png" width="110" alt="Sport bumper, low poly car part (front bumper, street level)"> | Street<br>`n1` | **Sport bumper**<br>[`front_bumper_n1.glb`](models/front_bumper/front_bumper_n1.glb) | 68 | 1.60 m × 42 cm × 20 cm | 9.5 KB |
| <img src="previews/front_bumper/front_bumper_n2.png" width="110" alt="Bumper with splitter, low poly car part (front bumper, sport level)"> | Sport<br>`n2` | **Bumper with splitter**<br>[`front_bumper_n2.glb`](models/front_bumper/front_bumper_n2.glb) | 104 | 1.60 m × 43 cm × 29 cm | 12.5 KB |
| <img src="previews/front_bumper/front_bumper_n3.png" width="110" alt="Bumper with splitter and reinforcement, low poly car part (front bumper, competition level)"> | Competition<br>`n3` | **Bumper with splitter and reinforcement**<br>[`front_bumper_n3.glb`](models/front_bumper/front_bumper_n3.glb) | 160 | 1.60 m × 43 cm × 36 cm | 17.9 KB |
| <img src="previews/front_bumper/front_bumper_n4.png" width="110" alt="Reinforced rally bumper, low poly car part (front bumper, rally level)"> | Rally<br>`n4` | **Reinforced rally bumper**<br>[`front_bumper_n4.glb`](models/front_bumper/front_bumper_n4.glb) | 196 | 1.60 m × 45 cm × 36 cm | 22.7 KB |
| <img src="previews/front_bumper/front_bumper_n5.png" width="110" alt="Fiber rally bumper with reinforcement, low poly car part (front bumper, full build level)"> | Full build<br>`n5` | **Fiber rally bumper with reinforcement**<br>[`front_bumper_n5.glb`](models/front_bumper/front_bumper_n5.glb) | 208 | 1.60 m × 45 cm × 36 cm | 23.7 KB |

### Auxiliary lights

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/auxiliary_lights/auxiliary_lights_stock.png" width="110" alt="Stock auxiliary lights, low poly car part (auxiliary lights, stock level)"> | Stock<br>`stock` | **Stock auxiliary lights**<br>[`auxiliary_lights_stock.glb`](models/auxiliary_lights/auxiliary_lights_stock.glb) | 60 | 80 cm × 16 cm × 9 cm | 11.9 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n1.png" width="110" alt="Two driving lights, low poly car part (auxiliary lights, street level)"> | Street<br>`n1` | **Two driving lights**<br>[`auxiliary_lights_n1.glb`](models/auxiliary_lights/auxiliary_lights_n1.glb) | 304 | 72 cm × 20 cm × 13 cm | 23.9 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n2.png" width="110" alt="Four driving lights, low poly car part (auxiliary lights, sport level)"> | Sport<br>`n2` | **Four driving lights**<br>[`auxiliary_lights_n2.glb`](models/auxiliary_lights/auxiliary_lights_n2.glb) | 636 | 72 cm × 17 cm × 13 cm | 43.5 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n3.png" width="110" alt="Bar with four long-range lights, low poly car part (auxiliary lights, competition level)"> | Competition<br>`n3` | **Bar with four long-range lights**<br>[`auxiliary_lights_n3.glb`](models/auxiliary_lights/auxiliary_lights_n3.glb) | 612 | 1.22 m × 31 cm × 14 cm | 40.9 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n4.png" width="110" alt="Rally light bar, low poly car part (auxiliary lights, rally level)"> | Rally<br>`n4` | **Rally light bar**<br>[`auxiliary_lights_n4.glb`](models/auxiliary_lights/auxiliary_lights_n4.glb) | 704 | 1.22 m × 33 cm × 16 cm | 48.7 KB |
| <img src="previews/auxiliary_lights/auxiliary_lights_n5.png" width="110" alt="Rally LED bar, low poly car part (auxiliary lights, full build level)"> | Full build<br>`n5` | **Rally LED bar**<br>[`auxiliary_lights_n5.glb`](models/auxiliary_lights/auxiliary_lights_n5.glb) | 224 | 1.24 m × 19 cm × 8 cm | 27.0 KB |

### Mud flaps

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/mud_flaps/mud_flaps_stock.png" width="110" alt="Stock mud flaps, low poly car part (mud flaps, stock level)"> | Stock<br>`stock` | **Stock mud flaps**<br>[`mud_flaps_stock.glb`](models/mud_flaps/mud_flaps_stock.glb) | 60 | 26 cm × 16 cm × 1 cm | 12.0 KB |
| <img src="previews/mud_flaps/mud_flaps_n1.png" width="110" alt="Rubber mud flaps, low poly car part (mud flaps, street level)"> | Street<br>`n1` | **Rubber mud flaps**<br>[`mud_flaps_n1.glb`](models/mud_flaps/mud_flaps_n1.glb) | 60 | 30 cm × 24 cm × 1 cm | 12.0 KB |
| <img src="previews/mud_flaps/mud_flaps_n2.png" width="110" alt="Rally mud flaps, low poly car part (mud flaps, sport level)"> | Sport<br>`n2` | **Rally mud flaps**<br>[`mud_flaps_n2.glb`](models/mud_flaps/mud_flaps_n2.glb) | 72 | 34 cm × 36 cm × 1 cm | 13.1 KB |
| <img src="previews/mud_flaps/mud_flaps_n3.png" width="110" alt="Reinforced rally mud flaps, low poly car part (mud flaps, competition level)"> | Competition<br>`n3` | **Reinforced rally mud flaps**<br>[`mud_flaps_n3.glb`](models/mud_flaps/mud_flaps_n3.glb) | 124 | 35 cm × 46 cm × 14 cm | 18.0 KB |
| <img src="previews/mud_flaps/mud_flaps_n4.png" width="110" alt="Polyurethane mud flaps, low poly car part (mud flaps, rally level)"> | Rally<br>`n4` | **Polyurethane mud flaps**<br>[`mud_flaps_n4.glb`](models/mud_flaps/mud_flaps_n4.glb) | 124 | 37 cm × 48 cm × 14 cm | 18.0 KB |
| <img src="previews/mud_flaps/mud_flaps_n5.png" width="110" alt="Competition polyurethane mud flaps, low poly car part (mud flaps, full build level)"> | Full build<br>`n5` | **Competition polyurethane mud flaps**<br>[`mud_flaps_n5.glb`](models/mud_flaps/mud_flaps_n5.glb) | 148 | 39 cm × 50 cm × 14 cm | 20.0 KB |

## Conversions

![Mosaic of the conversions parts at every level](docs/conversions.jpg)

### All-wheel-drive conversion

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_stock.png" width="110" alt="Stock all-wheel-drive conversion, low poly car part (all-wheel-drive conversion, stock level)"> | Stock<br>`stock` | **Stock all-wheel-drive conversion**<br>[`all_wheel_drive_conversion_stock.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_stock.glb) | 172 | 76 cm × 24 cm × 26 cm | 13.8 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n1.png" width="110" alt="All-wheel drive with viscous coupling (heavy), low poly car part (all-wheel-drive conversion, street level)"> | Street<br>`n1` | **All-wheel drive with viscous coupling (heavy)**<br>[`all_wheel_drive_conversion_n1.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n1.glb) | 436 | 60 cm × 26 cm × 1.51 m | 27.3 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n2.png" width="110" alt="All-wheel drive with viscous center differential, low poly car part (all-wheel-drive conversion, sport level)"> | Sport<br>`n2` | **All-wheel drive with viscous center differential**<br>[`all_wheel_drive_conversion_n2.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n2.glb) | 388 | 60 cm × 26 cm × 1.51 m | 24.7 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n3.png" width="110" alt="Lightened all-wheel drive with viscous center differential, low poly car part (all-wheel-drive conversion, competition level)"> | Competition<br>`n3` | **Lightened all-wheel drive with viscous center differential**<br>[`all_wheel_drive_conversion_n3.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n3.glb) | 388 | 60 cm × 26 cm × 1.51 m | 25.8 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n4.png" width="110" alt="All-wheel drive with mechanical center differential, low poly car part (all-wheel-drive conversion, rally level)"> | Rally<br>`n4` | **All-wheel drive with mechanical center differential**<br>[`all_wheel_drive_conversion_n4.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n4.glb) | 424 | 60 cm × 26 cm × 1.51 m | 28.8 KB |
| <img src="previews/all_wheel_drive_conversion/all_wheel_drive_conversion_n5.png" width="110" alt="Competition all-wheel drive with mechanical center differential, low poly car part (all-wheel-drive conversion, full build level)"> | Full build<br>`n5` | **Competition all-wheel drive with mechanical center differential**<br>[`all_wheel_drive_conversion_n5.glb`](models/all_wheel_drive_conversion/all_wheel_drive_conversion_n5.glb) | 424 | 60 cm × 26 cm × 1.51 m | 28.8 KB |

### Seam-welded shell

| Preview | Level | Part | Triangles | Size (W × H × D) | File size |
|---|---|---|---|---|---|
| <img src="previews/seam_welded_shell/seam_welded_shell_stock.png" width="110" alt="Stock seam-welded shell, low poly car part (seam-welded shell, stock level)"> | Stock<br>`stock` | **Stock seam-welded shell**<br>[`seam_welded_shell_stock.glb`](models/seam_welded_shell/seam_welded_shell_stock.glb) | 192 | 1.22 m × 40 cm × 1.01 m | 15.5 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n1.png" width="110" alt="Welded mounting points, low poly car part (seam-welded shell, street level)"> | Street<br>`n1` | **Welded mounting points**<br>[`seam_welded_shell_n1.glb`](models/seam_welded_shell/seam_welded_shell_n1.glb) | 480 | 1.22 m × 40 cm × 1.01 m | 35.0 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n2.png" width="110" alt="Shell with welded reinforcements, low poly car part (seam-welded shell, sport level)"> | Sport<br>`n2` | **Shell with welded reinforcements**<br>[`seam_welded_shell_n2.glb`](models/seam_welded_shell/seam_welded_shell_n2.glb) | 600 | 1.22 m × 40 cm × 1.01 m | 43.5 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n3.png" width="110" alt="Shell seam-welded at the strut towers, low poly car part (seam-welded shell, competition level)"> | Competition<br>`n3` | **Shell seam-welded at the strut towers**<br>[`seam_welded_shell_n3.glb`](models/seam_welded_shell/seam_welded_shell_n3.glb) | 836 | 1.22 m × 40 cm × 1.01 m | 62.7 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n4.png" width="110" alt="Competition shell, low poly car part (seam-welded shell, rally level)"> | Rally<br>`n4` | **Competition shell**<br>[`seam_welded_shell_n4.glb`](models/seam_welded_shell/seam_welded_shell_n4.glb) | 888 | 1.22 m × 40 cm × 1.01 m | 66.3 KB |
| <img src="previews/seam_welded_shell/seam_welded_shell_n5.png" width="110" alt="Seam-welded competition shell, low poly car part (seam-welded shell, full build level)"> | Full build<br>`n5` | **Seam-welded competition shell**<br>[`seam_welded_shell_n5.glb`](models/seam_welded_shell/seam_welded_shell_n5.glb) | 1,024 | 1.22 m × 40 cm × 1.01 m | 75.8 KB |

## Folders

- `models/<part>/<part>_<level>.glb`: one part at one level (`stock`, `n1` to `n5`, `special`).
- `textures/`: the 4 textures of 64 × 64 px (`carbon.png`, `metal.png`, `plastic.png`, `rubber.png`), the same ones embedded in the `.glb` files.
- `previews/<part>/<part>_<level>.png`: three-quarter view of each file.
- `catalog.json`: sections, part types, levels, names, dimensions, triangles, materials and file paths.
- `docs/`: cover, overall mosaic and one mosaic per section.

## FAQ

### What format are the parts in?

Binary glTF 2.0 (`.glb`), one file per part and per level, with the mesh, materials and textures embedded. The textures are also included as loose PNG files.

### Which game engines and 3D programs can open them?

Any game engine, web 3D library or 3D editor that reads glTF 2.0. There are no proprietary extensions: only mesh, vertex colors, simple materials and PNG textures.

### Can I use them in a commercial game?

Yes. The parts are public domain (CC0 1.0): use, modify and redistribute them, including in commercial projects, without asking permission or giving credit. Credit is welcome (see [`CITATION.cff`](CITATION.cff)).

### What are the upgrade levels for?

Each part appears at every stage of a tuning tree, from stock to full rally build, so a garage, shop or upgrade menu can show the part the player is about to buy and swap it in place.

### Do the parts actually work?

They are models to look at, not engineering parts: the shape resembles the real part (turbocharger with a scroll housing, cage with tubes, vented disc with caliper), but the dimensions are game dimensions.

### How were they made?

By script: each part is assembled in code from cylinders, bevelled boxes and tubes and exported to glTF. Each level was split into its own file, opened again and rendered to check the preview.

## More free CC0 packs by the same author

- [Rally Cars Low Poly 3D Models](https://kkyqr.itch.io/rally-cars-low-poly-3d-models)
- [Car Wheels & Tires Low Poly 3D Models](https://kkyqr.itch.io/car-wheels-tires-low-poly-3d-models)
- [Low Poly Characters: Rigged & Animated 3D People](https://kkyqr.itch.io/low-poly-characters-rigged-animated)
- [Race Track & Street Props Low Poly 3D](https://kkyqr.itch.io/race-track-street-props-low-poly-3d)
- [Retro Town Buildings Low Poly 3D](https://kkyqr.itch.io/retro-town-buildings-low-poly-3d)
- [Nature & Countryside Low Poly 3D Models](https://kkyqr.itch.io/nature-countryside-low-poly-3d-models)
- [Brazil Landmarks Low Poly 3D Models](https://kkyqr.itch.io/brazil-landmarks-low-poly-3d-models)
- [Agribusiness & Agriculture 3D Props](https://kkyqr.itch.io/agribusiness-agriculture-3d-props)

## License

Public domain ([CC0 1.0](LICENSE)): use, modify and redistribute, including in commercial projects, without asking permission or giving credit. Credit to Kayque Rotondo is welcome; citation metadata is in [`CITATION.cff`](CITATION.cff).
