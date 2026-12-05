# Architecture — G0261: Train Switch Race

## Audio & Directed Graph Simulation

- **`RailAudio`:** Procedural Web Audio effects for metallic switch point clacks (`playSwitchClack`), two-tone brass whistle (`playWhistle`), speed-scaled steam chugs (`updateChug`), crash noise, and win/lose fanfares.
- **Normalized Graph (`nx`, `ny`):** Track nodes use normalized `[0, 1]` coordinates scaled dynamically to the canvas viewport; `advanceTrain` carries edge overflow smoothly across consecutive edges.
