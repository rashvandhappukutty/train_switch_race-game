# G0261: Train Switch Race

A 2D HTML5 Canvas railway graph and switch-routing race game. Flip track junctions to guide your Blue Express to the Checkered Finish Station ahead of the Red Rival Locomotive while avoiding dead-end buffers and patrolling yard blockers.

## Running the Game

Open `g0261_train_switch_race.html` directly in any modern browser.

## Controls

- **Flip Switch Junction:** Click directly on any numbered switch node on the track, click its button in the bottom Quick-Switch Bar, or press keys `1`–`9`
- **Express Boost:** Hold `Space` or press and hold `⚡ BOOST` (`1.65×` speed)
- **Pause & Plan:** Press `P` or click `PAUSE` (switches can still be toggled while paused)
- **Restart Stage:** Press `R` or click `↻ RESTART`

## Railway Graph & Hazards

- **Node Types:** `start_player`, `start_rival`, `switch` (toggles between `outEdges[0]` and `outEdges[1]`), `merge`, `bumper` (dead-end crash for player; bounces rival), and `finish`
- **Shared Junctions:** Switches on shared main lines route **both** your train and the Red Rival—divert the rival onto longer loops or sidings
- **Patrolling Blockers:** Yellow maintenance handcars and yard shuttles patrol along assigned edges (`collision radius < 26px`); train-to-train collisions (`< 24px`) also halt the race
