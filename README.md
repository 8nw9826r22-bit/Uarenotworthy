# Simflat – Otok Mali (karst island)

Open `index.html` through any static server (e.g. `python3 -m http.server`) or GitHub Pages. No build step; three.js r128 and GLTFLoader are bundled.

## The island (0.125 km²)
A bare Dalmatian karst island: pale limestone pavement, nearly treeless.
- **Terrain (1 m height grid):** stepped limestone benches (1.2 m risers), a clint-and-grike pavement (slabs at different levels split by fissures), larger fissure blocks, solution dolines (closed depressions with terra-rossa floors and the only real trees), raised limestone shelf coast. A 1024 px procedural limestone texture (slab tint, fissures, rills, lichen, bump-mapped) is layered on top.
- **Coast:** three pocket pebble beaches in coves, flanked by the limestone shelf, over turquoise shallows.
- **Ring road** (~1.0 km, 6.2 m tarmac, 34 m inland) and a **gravel track** (Shack Track) to **the shack** in the middle of the island: a run-down timber shack built from individual weathered boards (some missing), rusted corrugated sheets (some lifted or gone), dark interior, rubble footing, broken door and shutter, debris.
- Vegetation is sparse: ~560 shrubs/trees (alpha-tested needle/olive/shrub leaf textures on smooth-shaded canopies, bark trunks), ~9,000 dry-grass tufts in fissures and doline flanks, ~1,500 limestone blocks (bedding-plane tops, rounded arrises, limestone texture) and ~5,000 scattered pebbles.
- Materials: chip-seal asphalt (aggregate, wheel polish, patches, cracks, gritty edges), multi-scale limestone texture with fine-scale bump and scarp staining, weathered grey timber and rust/galvanised sheet on the shack.

## Driving
All four cars (M140i default, M6 GT3, 4C, Bronco) can drive the ring road and the gravel track. Off the road, the karst stops every car, the Bronco included, within a few metres (benches, fissures, blocks, and a very high rolling resistance on bare rock, which models the broken pavement; this resistance is a tuned stand-in, not a simulation of clint-level geometry).
Enter respawn on the ring road · Backspace / RECOVER to safe ground · G switch look · F island map · N skip +1 h (Shift+N live time) · tilt-to-steer and pedal sliders kept. The minimap is removed.

## Honest status
- Terrain relief is geometry on a 1 m grid; finer fissures are texture + bump only (the physics adds a roughness term for the sub-metre relief on rock). Real fissure-level geometry would need a finer grid; to refine later.
- Off-road blocking is a mix of terrain + blocks + a tuned rock resistance. Tested by driving all four cars off the road in four directions at ~4 m/s: every car stalls within 13 m. It is not a hard barrier, so a hard enough hit at speed could carry a car further.
- Foliage is textured canopy volumes, not individual leaves/needles; no wind motion yet. Still no real-time ambient occlusion or reflections of the terrain.
- Not implemented: weather (rain, puddles, wet reflections, fog, wind), enterable interiors.
- Resolution adapts automatically to your measured frame rate. Tested only in a software renderer; real-GPU performance is unmeasured.
- Bright/low winter sun, long shadows (the clock follows real local time).

## Credits
BMW M140i by Ddiaz Design (CC BY 4.0). M6 GT3, Alfa 4C and Ford Bronco by Ddiaz Design (CC BY-NC-SA, non-commercial). All other art is procedural.
