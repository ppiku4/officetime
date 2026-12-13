# Officetime

Single-player web game. An office worker rides a motorbike through a Kolkata-style city to reach the office before time runs out. Low-poly 3D, built with Three.js r149 (`three.min.js`, loaded as a global script). Everything lives in `index.html`. No build step: open the file in a browser.

The game plan and original design notes are in `GAME_PLAN.md`.

## How the game works now

- **City:** a 401x401 grid of crossings (about 34 km square, effectively endless) with uneven block sizes from a hash: crossing coordinates are in `XS`/`ZS`, crossing (`MID`,`MID`) is at the origin and the office sits next to it. A street segment is `(i,j,ax)` (`ax`=1 joins (i,j)-(i+1,j), 0 joins (i,j)-(i,j+1)). Parks: `cand()` picks hashed candidates and `closed()` keeps one only if it has the lowest hash of the candidates touching its ends, so each crossing loses at most one road and the grid stays connected (a self-check on a window asserts this at load). `seg`, `segOk`, `cellSegs`, `segAt`, `segNear` work locally; nothing iterates the whole grid. Roads are two-way with two lanes each way. Traffic drives on the **left** (India). Road half-width `W=6.4`.
- **Curved city:** all game logic (positions, traffic, GPS, collisions) uses the square grid, but nothing is drawn square. `warp(x,z)` maps a game position to its drawn position and stretch. Chunk geometry is bent once while it is built (`city=true`, in `bake()`); every other scene child is bent each frame in `scene.updateMatrixWorld`; `draw()` bends the camera and `drawMap()` the minimap. Never store drawn positions in game state. Flags on `userData`: `raw` = already bent, `fix` = stretch with the city, none = only move and turn (vehicles, people). Anything long that is added to a chunk must be a `cube` or have `geometry.userData.long`, or it will not follow the curve.
- **Closed streets:** about 70% of closed segments are `built()` over (`fillStreet`, solid, roads end at a house front); the rest are parks. About 55% of crossings are T-junctions and every crossing keeps at least 3 roads.
- **Streaming:** a chunk is one block plus its top and left street segments, its top-left crossing (zebras, signal poles, lamp instances) and, on about a quarter of blocks, a petrol pump (`buildChunk`/`dropChunk`). `streamChunks()` runs each frame from `draw`: it builds the nearest missing chunk within `NEAR` m and drops chunks beyond `FAR` m. `reset()` builds all of them at once. Chunk randomness is seeded per block, so a block always looks the same. `PUMPS` holds only the pumps that are currently loaded. The ground plane follows the bike.
- **Street detail:** `streetDetail()` adds blue-and-white kerbs, cracks (smooth roads only), power poles with cables, and a hoarding on about 30% of open streets. It is baked into the chunk's street mesh; only hoarding faces are separate meshes. Ads are made up, listed in `ADS` and drawn on one canvas texture. It is all scenery: nothing collides with it.
- **Models:** all built in code from small parts (`cube`, `cyl`, `ring`, `ell`, `dome`, `limb`, `shell`) and merged by `bake()` into one mesh each, so extra parts cost triangles, not draw calls. `head()`/`torso()` are shared by `person()` and `seated()`; options such as `kurta`, `mo` (moustache), `specs` and `blouse` vary the look. Vehicles face -z; keep them within the `w`/`len` in `VEH`, which traffic uses. Building and tree parts are added every time a block streams in, so check chunk build time after changing them (about 7 ms on desktop). Windows and shutters are painted in `facadeTex()` and cost no triangles.
- **Riding off-road:** footpaths (up to `FOOT` from the road centre) and parks are rideable. `kerb()` only stops the bike at buildings, and `S.y` lifts it onto the kerb height.
- **Rough roads:** about 18% of open segments are potholed (`rough(i,j,ax)`, hashed; never the office street). `roughAt(x,z)` is true on the road between the stop lines, not on the footpath. There the bike is capped at `ROUGHV` (11 m/s, 14.3 with boost) and bounces with a light camera shake, cars drive at half speed and the police van at 10 m/s. They are brown on the minimap. The GPS ignores them (it stays shortest-distance), so avoiding them is the player's choice.
- **Speed breakers:** yellow-and-black humps on about 35% of smooth streets (`bump(i,j,ax)`, hashed; never the office street), one per street, between 30% and 70% of the way along. `bumpAt(x,z)` is the distance to one, on the road only. Below 9 m/s the bike just rolls over; faster, it hops, shakes and drops to 55% of its speed (no fine, no crash). Cars slow to 4 m/s and the police van to 10 m/s.
- **GPS:** `routeTo(T,fi,fj)` runs Dijkstra with a heap over a box around the target and crossing (fi,fj). `route()` caches the result on the target until the bike leaves the box. `gps()` picks the first turn at the next crossing (never a U-turn) and returns the path and route length. If the road ahead is closed, `nextNode` keeps returning the crossing you are in. The minimap turns with the bike (ahead is up), shows 320 m around it and pins far things to its edge.
- **Road coordinates:** a road position is `(dir, line, a, lat)`. `dir` 0..3 = N, E, S, W (`DIRS`). `line` is the road's x (N/S roads) or z (E/W roads). `a` is the distance along the direction of travel. `lat` is the sideways offset (negative = left; our lanes are at -1.6 and -4.8). Helpers: `roadPos`, `toRoad`, `nextNode`, `canGo`, `lineFor`, `yawOf`, `nodeA` (the `a` of a crossing).
- **Player bike:** free 2D physics with front-wheel steering (bicycle model, wheelbase `WB`). The steering angle ramps up and self-centres, and the turning circle widens with speed (`rmin=2.5+speed*.7`). Road friction plus air drag apply. Brake stops the bike; pressing brake again once stopped reverses. `kerb()` keeps the bike out of buildings. `roadFrame()` derives `S.dir/line/a/lat` from position and heading.
- **Signals:** 7 s green, 2 s yellow, 2 s all-red, alternating between N/S and E/W (`signal()`). Crossing the stop line on red costs ₹20. Pedestrians cross while the direction is red; hitting one costs ₹50.
- **Traffic AI** (`updateCars`): lane queues, stopping at signals, smooth arc turns, left turns only from the kerb lane and right turns only from the centre lane. Right-turners yield to oncoming traffic. Cars don't enter a crossing that cross traffic still occupies. Traffic density rises over the day and with day number.
- **Passengers:** green beacons. Stop next to one and they board automatically. Each passenger has a fare, a patience timer and a type (Student, Executive, Aunty with bags, Mystery rider). Drop-off happens by stopping in the blue zone (radius 8 m). Riding more than 25 m past the zone, running out of patience, or 3 crashes makes the rider jump off, costing ₹30.
- **Hitting a pedestrian:** ₹50 fine, the pedestrian flies off (`flyers`) and that walker stays away for 30 s. Four bystanders (`startMob`) then chase the bike along its trail (`S.trail`, followed by `chase()`) at 5.5-7 m/s. If one gets within 1.2 m, it's game over (`gameOver`): no salary, the same day starts again and savings are kept. They give up after 35 s or once they are 140 m away.
- **Police:** every red-light fine increments `S.reds`. On the 3rd, a police van (`startCop`) starts about 70 m back on the trail and chases at up to 20.5 m/s with a siren. If it catches you: ₹200 fine and the counter resets. You lose it once it falls 260 m behind or after 55 s.
- **Refuelling:** red beacons. Stopping at a pump starts it automatically: the attendant walks over, a hose appears and a pump display counts up. It stops when the tank is full, when you accelerate, or when it would leave less than ₹20. If you're broke, the boss gives a ₹60 advance once a day.
- **Petrol thief:** may appear while you wait at a red light and drains fuel until chased off (F or the pop-up).
- **End of day:** salary ₹200, cut by ₹3 per second late, plus a time bonus, fares, fines and fuel costs. Days and savings are saved in `localStorage`.
- **Controls:**
  - Desktop (full-window landscape): W gas, S brake/reverse, A/D steer, Space boost, F action, Esc pause.
  - Phone (portrait, `pointer:coarse`): on-screen ◀ ▶, Horn (sound only), Brake (press again to reverse), Go, Boost, and Pause at the top. Pad sizes use `--u`, set in `resize()`, so they scale with the game width.
- **Performance:** the game steps physics every frame in small substeps (no fixed timestep, which caused judder). Quality drops automatically below about 38 fps (shadows off, then lower resolution). An fps counter shows bottom-right.

## Testing approach used so far

Headless Chromium through Playwright with SwiftShader:

```
chromium --use-gl=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist
```

In tests, stop the loop with `renderer.setAnimationLoop(null)` and call `update(dt)` / `draw(now)` directly. Useful checks:

- Car overlap count (should be 0).
- Scripted rides through crossings using closed-loop steering.
- Real-time keyboard runs for pickup, drop and refuel.
- A ride that ends with `state==='end'` is not always an arrival: check the distance to `OFFICE`, because a game over ends the day too.
