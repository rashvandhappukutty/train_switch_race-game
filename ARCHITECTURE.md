# Architecture — G0261: Train Switch Race

## Audio & Directed Graph Simulation

- **`RailAudio`:** Procedural Web Audio effects for metallic switch point clacks (`playSwitchClack`), two-tone brass whistle (`playWhistle`), speed-scaled steam chugs (`updateChug`), crash noise, and win/lose fanfares.
- **Normalized Graph (`nx`, `ny`):** Track nodes use normalized `[0, 1]` coordinates scaled dynamically to the canvas viewport; `advanceTrain` carries edge overflow smoothly across consecutive edges.

## 2D Railway Rendering Engine

- **Tracks (`drawTrackEdge`):** Draws gravel ballast beds, wooden sleepers, parallel steel rails, and animated directional chevrons on active switch branches.
- **Nodes & Rolling Stock (`drawNodes`, `drawLocomotive`, `drawBlocker`):** Renders interactive switch hubs with pulse animations and pointer needles, checkered finish platforms, flashing hazard blockers, steam particles, and locomotives with headlight beams.
