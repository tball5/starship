# Starbase Pad Blueprint

An interactive 3D blueprint of the Starship launch site at Starbase, Texas, with the Pad 2 launch mount and flame trench. It's drawn as a glowing technical drawing over a golden-hour Boca Chica landscape. You can run a full mission, from steam billowing out of the trench at ignition through liftoff, Max-Q, hot staging, Super Heavy's boostback and tower catch, Starship's climb to a 200 km orbit over a round Earth, one sped-up orbit, re-entry and Starship's own tower catch. A **Realistic** button swaps the drawing for a steel, sunlit version of the same scene.

It's a single web page (`index.html`) plus a local copy of [three.js](https://threejs.org) r187. There's no build step and nothing to install.

## Running it

The page loads three.js as a JavaScript module, and browsers block modules on pages opened straight from disk (`file://`). Serve the folder over HTTP instead:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Any static file server works (`npx serve`, VS Code Live Server, and so on). On GitHub Pages it works as is: publish the repository root, and keep the `vendor/` folder next to `index.html`.

If the page can't start, it explains why instead of staying blank. It catches three cases: the page was opened from disk, `vendor/three` is missing, or the device has no WebGL.

## Controls

| Action | Mouse / keyboard | Touch |
| --- | --- | --- |
| Look around (or orbit the rocket, or the globe, while following it) | Drag | Drag |
| Move forward / back (or zoom while following) | Scroll | Pinch |
| Fly | W A S D, arrow keys, Q / E down / up, Shift for speed | — |
| Pause / resume | P | Pause button |
| Slow down / speed up time (×1, ×5, ×20; ×200 while coasting in orbit) | − / + buttons | − / + buttons |
| Skip ahead during the orbit and return | Skip button (Launch control) | Skip button |
| Inspect a part | Click it | Tap it |
| Switch between the blueprint and realistic looks | Realistic button (Camera panel) | Realistic button |

The **Camera** panel has preset views, follow ship / follow booster, the stage-separation view, callouts with dimension lines, the vehicle data sheet and the performance monitor.

## Files

```
index.html               the whole app: styles, page, scene and simulation, plus coastline data at the end
vendor/three/            three.js r187
  three.module.min.js    official ES module build, minified into one file (see "Updating three.js")
  LICENSE                three.js MIT license
README.md
```

### Inside `index.html`

The script is split into 11 numbered chapters. There's a table of contents at the top of the script.

1. **Setup**: renderer, the two scenes (Earth in kilometres, site in metres), cameras, sun, `SPEC` (every vehicle and site figure), shared math, and the **shared state** block. Every variable or page element used by more than one chapter is declared in that block.
2. **Drawing kit**: blueprint materials, realistic materials (`SURF`, `REAL`, `SKIN`), shape helpers, `LINE_LIFT`.
3. **Vehicle**: Super Heavy and Starship models, sized from `SPEC`.
4. **Launch site**: Pad 2 launch mount and flame trench, tower and chopsticks, tank farm, pad lines. It then merges fixed parts into a few draw calls (`bake()`).
5. **Landscape**: terrain, dunes, beach, Gulf water shader, the solid flame-trench pit, scrub, road.
6. **Earth & sky**: sky dome, stars, globe, city lights, atmosphere, flight trails.
7. **Exhaust**: particle plumes, and the steam clouds that roll out of both ends of the flame trench.
8. **Flight**: countdown events, scripted ship ascent, simulated booster return, Starship's scripted orbit and return, launch controls.
9. **Camera**: preset views, follow-orbit, look / move / fly.
10. **Interface**: callouts, part inspector, telemetry, vehicle data sheet, performance monitor.
11. **Main loop**: the realistic look (`post`, `makeSkyMap`, `updateLook`, `setLook`), then one frame, with a frame-rate cap and a calm mode that saves power.

The coastline data (Natural Earth 1:50m land) sits in a `<script type="text/plain" id="land-data">` block at the end of the file.

### Changing the vehicle or site

Edit `SPEC` in chapter 1. The models, callouts, inspector, vehicle data sheet, countdown log text and tower catch all read from it. For example:

- Booster engine rings (`BOOSTER_RINGS`) set the engine count, the gimballed and fixed counts, the exhaust groups and the MECO log line.
- `SPEC.ship.height` sets the ship's tank length. The nose and skirt lengths are `NOSE` and `SKIRT` in chapter 3.
- The launch mount and flame trench sizes are `SPEC.site.mount`, `mountBase` and `trench` (estimated from photos). The trench shape is `bucketY()` in chapter 4; the mount, the trench, the solid pit, the ground lines, the water and the steam all follow it.
- The catch point (`CATCH_POS`, chapter 8) is computed from the grid-fin dimensions (`FIN_Y`, `FIN_T`) and chopstick dimensions (`CH`, `CARRIAGE_LIFT`, `ARM_Y`, `ARM_H`). If you move the fins or arms, the booster still lands on the arms.
- The ship catch works the same way: `SHIP_CAR` (chapter 8) puts the arm tops under the catch pins (`PIN_Y`, chapter 3), with the ship `SHIP_GAP` metres above Super Heavy.

## What changed in this round

This round started from a code review of the version uploaded on Oct 21, 2026 (commit `dfa829d`).

**three.js r147 from a CDN → r187 in the repo** (commit `a2f07b2`)
- three.js r187 is committed under `vendor/three/` and loaded with an import map. It's the official npm release, minified into a single file (750 KB, about 190 KB gzipped; see "Updating three.js"). The r147 global `three.min.js` used before was removed upstream in r160, so the page couldn't be upgraded without this move. It also no longer depends on jsDelivr being reachable.
- The look is kept the same. Two three.js defaults changed after r147: color management, and physical light units. The page turns color management off with linear output and multiplies both light intensities by π, which is what r147 did internally. Screenshots before and after match within one or two color levels.
- `THREE.Clock` (deprecated in r183) is replaced with `performance.now()` timing.
- A boot guard shows a clear message if three.js or WebGL fails to start.

**Review fixes** (commit `0674b26`)
- **Ground lines**: every line drawn on the ground uses one `LINE_LIFT` constant. The renderer's logarithmic depth buffer writes depth from the shader, so `polygonOffset` silently does nothing. The road's unused offset was removed, and the tank farm outline is now lifted like the rest. The z-fighting fix in `dfa829d` had missed it.
- **Shoreline**: its numbers are defined once (`SHORE_K`). The water shader's shoreline function is generated from them, so the foam can't drift off the beach.
- **`SPEC` is the single source**: engine counts, stack height, grid fins, clamps, tower height and ship lengths are derived from it instead of being typed twice. The tower catch is computed from named dimensions instead of copied numbers.
- **Declaration order**: shared state and page elements are declared before anything uses them. ESLint's `no-use-before-define` reports 0 findings, down from about 90. `var` was removed.
- **Dead code**: removed `COARSE`, `SPACE` and `clamp01`.
- **Keyboard**: flying keys are ignored while the vehicle data sheet is open, and arrow keys scroll the inspector and data sheet instead of moving the camera.
- **Same scene every load**: scrub, stars and city lights use a seeded random generator. Exhaust and launch shake stay random on purpose.

**Verified** in headless Chromium at 1440×900 and 390×844: the full mission runs from countdown to orbit, including the booster catch, with no console errors or warnings. All three boot-guard messages were checked, and so was the keyboard behavior.

**Pad 2 launch mount, flame trench and steam** (December 2026)

The new pad and steam were designed in a separate copy of the page. This round brought them into the repo version, on three.js r187 with all the fixes above, and fixed what the review of that copy found:
- **New, from that copy:**
  - A square steel launch mount with a water-cooled top plate, standing on sloped walls along the rims of a sunken flame trench.
  - A double-sided flame bucket that splits the exhaust at its ridge and sends it out both ends of the trench.
  - Steam clouds that billow out of the trench exits and tower up, lit orange at the base by the engines.
  - A new Engines view from down in the trench.
  - Inspector and data-sheet entries for the pad and trench.
- **Fixed during the move:**
  - **Jagged ground at the trench.** The ground mesh couldn't follow the trench walls and left spikes and patches of sea water along the rim. The ground now stops exactly at the trench edge, and the trench has its own solid concrete pit.
  - **No depth in the pit.** The scene has no shadow maps, so the pit shades itself: the low western sun lights only a band along the top of the east wall, the deck shades the middle, and the floor darkens with depth and into the corners. The blueprint fill over the trench is lighter, so the concrete shows through.
  - **Camera jumping out of the trench.** In the Engines view, the first scroll or key press used to lift the camera out of the trench. The camera may now go down to 1.5 m above the trench floor.
  - **Lines floating over the pit.** The floor grid, the pad outline and its hatching now stop at the trench edges.
  - The trench now hides from orbit with the rest of the site, and its line details use `LINE_LIFT`.
  - The steam's light follows the real sun as you move around it, instead of being fixed to the screen.
  - Removed a duplicate `buildTrench` and an unused color, and restored `COARSE`, which the steam uses to limit puff size on phones.

**Deluge water jets** (December 2026)
- Water now sprays up from 36 outlets in the flame bucket, the real pad's way of cooling the plume and soaking up the noise. It turns on at T−5 s, runs through liftoff and shuts off at T+10 s. The countdown log shows both events, and the trench's inspector entry lists the outlets and timing.
- You see the white jets clearly for about 3–4 seconds before ignition. After that the exhaust and steam mostly cover them; they show again briefly as the rocket climbs away.
- The jets are a third kind of particle (`pKind` 3) with their own ring of 3,000 droplets and their own soft round material. They fall under gravity, stop at the underside of the mount deck and vanish when they land in the trench.
- To change them, edit the constants in chapter 4: `DELUGE_ON` and `DELUGE_OFF` (seconds), `DELUGE_JET` (jet speed in m/s) and the `DELUGE` outlet layout.

**Starship's orbit, return and tower catch** (December 2026)

The mission no longer ends in orbit. After orbit insertion the ship flies once around Earth and comes home to the tower:

1. **Orbit, sped up.** Eight seconds after orbit insertion, time jumps to ×200 and the camera pulls back to a whole-globe view. A faint ring shows the orbit, a bright trail fills it in, and a dot marks the ship. The first 40 minutes of the orbit pass in about 11 seconds. Meanwhile the chopsticks set Super Heavy down on the launch mount, let go and climb to the ship-catch height.
2. **Deorbit.** About halfway round, time slows to ×20, the camera glides back to the ship, and it turns engines-first for a 70-second braking burn.
3. **Coast** to the edge of the atmosphere at ×200, turning belly-first on the way.
4. **Re-entry** at ×20, from 120 km. The heat shield glows and a pink-orange plasma stream pours off the ship, brightest at peak heating (about 70 km, 7 km/s). The flaps trim, and the log calls out the radio blackout.
5. **Belly-flop** at ×5. Once subsonic, the ship falls flat toward the tower, steering with its flaps.
6. **Flip and landing burn** at ×1. At about 700 m the three sea-level engines light, the forward flaps fold back and the ship swings upright in about five seconds.
7. **Catch.** The chopsticks close on the ship's catch pins, right above the Super Heavy that launched it, at about T+1:47:00. A mission-complete card sums up the flight, with a replay button.

How it's built:
- **A script, like the ascent.** The ship's altitude and ground speed against time since the deorbit burn are knots on smooth curves (`RET_A`, `RET_VG` in chapter 8), shaped after the Space Shuttle's entry and Starship's test flights. The remaining distance is the integral of the ground speed, and the deorbit burn starts exactly that far from the tower, so the ship always arrives at the catch point. The timeline's key moments are `TAU` in chapter 1.
- **Earth doesn't turn in this simulation,** so one orbit brings the ship back over Starbase. In reality Earth turns about 22° per orbit, and a return to the launch site takes more planning. The ship info panel says so.
- **Attitude** (`retAttitude`): the belly always meets the wind. The ship's axis stays 70° off its path (85° in the final drop), so the nose is 70° up at entry, about 50° at 18 km, and nearly flat once the ship is falling straight down. Then comes the flip. The ship rolls during the deorbit prep so its heat shield faces the direction of travel and its catch pins line up with the arms.
- **New model parts:** the four flaps now swing on hinges (they were merged into the hull before), there are two catch pins, and there's a plasma glow made of two additive shells plus a small particle stream that rides with the ship, so it looks the same at any time warp.
- **Time warp:** a ×200 step, allowed only while coasting in orbit. Everywhere else time is capped at ×20. The return sets the warp itself at each phase, and you can still change it.
- **Camera:** a new whole-globe view pivots on Earth's centre, with the orbit's axis as "up". It sits 25° off the orbit plane, so the orbit reads as a ring and the deorbit point is on the near side. The camera swings around the globe on the way in and out, never through it. Drag turns the globe and scroll zooms. Follow ship takes you back.

**Verified** in headless Chromium: the whole return runs from orbit insertion to the catch with no console errors, at the automatic time warps and with jumps to each phase. Close-ups confirm the catch pins rest on the arms with the ship 8 m above the booster. ESLint reports 0 findings.

### Skip button and descent fix (December 2026)

- **Skip button.** Once the ship is in orbit, a button beside Pause jumps to the next big moment: **Skip to deorbit**, **Skip to re-entry**, then **Skip to landing** (the last seconds of the belly-flop). It runs the same simulation without drawing it (`skipAhead`, chapter 8), so the log, the booster's set-down and the flight path match a flight you watched. The jump dips to black and cuts to the ship. The stops are in `SKIPS`.
- **Descent attitude.** Between about 34 km and 8 km the ship used to tip flat while still moving fast sideways, so it briefly flew nose-first like an airplane. The heat shield now stays within 20° of the airflow from entry until the flip.
- **Night side.** In the realistic look the ship is easier to see in Earth's shadow, where the deorbit burn happens.

### Blueprint / Realistic looks (December 2026)

The **Realistic** button switches the whole scene, and the page remembers the choice. Blueprint stays the default and still draws straight to the screen as before.

What the realistic look adds:
- **Physically based materials** with metalness, roughness and surface bumps: welded stainless steel, hexagonal heat-shield tiles, Raptor metal, painted steel, concrete and white tanks. The detail is computed in the shaders (`SURF`, chapter 2), so there are no texture files to download. Each detail fades out before it gets smaller than a pixel.
- **Solid structures.** The drawing's lattices become steel: tower, chopsticks, quick-disconnect arm, grid fins and hot-stage struts (`beams()`).
- **Reflections and sky light from the page's own sky** (`makeSkyMap`) instead of a downloaded HDRI photo, so they always match: sunset at the pad, black space over a lit Earth in orbit, dark in Earth's shadow.
- **Shadows** from the low sun, redrawn only when something moves, plus soft contact shade around the tower base and tanks. The engines light up the pad at ignition.
- **HDR finishing** (`post`): 4x MSAA, bloom on the brightest parts, a filmic tone curve and a little dither against banding.
- **Ground and sea:** soil detail, concrete slabs with joints, and water that mirrors the sky.

**Speed.** If frames run well over budget, the realistic look lowers its render resolution in steps, down to 55%; switching looks resets it. Touch devices get a smaller shadow map, a smaller sky map and one less bloom step.

**Left out on purpose:** temporal anti-aliasing and motion blur (three.js's WebGL renderer has no built-in version, and every custom shader would need motion data), and screen-space reflections (costly, and they break with the page's two-pass depth).

**Verified** in headless Chromium: pad, ignition, staging, orbit, re-entry, landing burn and catch, desktop and phone sizes, with no console errors. Clicking parts, stage separation, reset, repeated switching and reloading all work. Blueprint matches the previous version pixel for pixel in two test views, apart from the moving waves and a hairline crack along the trench rim that is now sealed. Real GPU and phone frame rates were not measured.

## Where it stands, and what's next

The page works, loads its engine from the repo, and the issues found in the review are fixed. These suggestions from the review were **not** part of this round:

- **Performance monitor is on by default.** It's a developer tool; hide it by default, or show it only with `?debug` or a key. Its CSS also duplicates `.panel`.
- **Accessibility.**
  - `#stage` needs `role="img"` for its label to be read.
  - The vehicle data sheet doesn't keep keyboard focus inside it.
  - The part inspector is only reachable by clicking the 3D scene.
- **Frame rate while dragging.** The 30 fps cap (`MAX_FPS`) also applies during interaction. 60 fps while touching and 30 fps when idle would feel smoother on high-refresh screens.
- **Coastline data** is about 106 KB on one line inside `index.html`. Moving it to `land-data.js` would make the file easier to edit and diff.
- **Splitting the script into modules** along the chapter lines (`vehicle.js`, `site.js`, `flight.js` and so on, plus `styles.css`). Now that the page loads as a module, this is a small step.
- **Chapters still reach into each other.** The flight chapter updates interface panels and camera state directly. A few small `ui.*` / `cam.*` functions would make the boundaries clean.
- **Steam and water on phones.** Steam puffs can be up to 140 px across on phones (260 px on desktop), and the deluge adds up to 3,000 small droplets during the countdown. Check the performance panel on a real phone during liftoff; if frames drop, lower `uCap`, the steam count or the deluge rate in `emitDeluge`.
- **Steam draw order.** Steam puffs aren't sorted by distance, so overlapping edges can occasionally pop.
- **The realistic look on real devices.** Its frame rate has only been tried on a software renderer. Check the performance panel on a phone at liftoff; `LEVELS` and `samples` in `post`, and `mapSize` in chapter 1, are the first things to lower.
- **The return on phones.** The re-entry plasma adds up to 600 glowing particles and two see-through shells. Check the frame rate on a real phone during re-entry.
- **Return ideas:** rotate Earth for real and plan the orbit to match, or lower the ship onto the booster after the catch so the full stack stands on the pad again.
- **Smaller items.**
  - `INFO` entries are unlabeled arrays (`[eyebrow, title, body, rows]`) and would read better as objects.
  - The two `<style>` blocks should be merged.
  - The phone layout uses fixed pixel offsets that depend on the telemetry panel's height.

## Updating three.js

`vendor/three/three.module.min.js` is the official npm build of three.js (`three.module.js` plus the `three.core.js` it imports), combined and minified with esbuild. The output is reproducible: the same three.js and esbuild versions always give the same file. To rebuild it, or to check the committed copy, run:

```bash
npm pack three@0.187.0
tar xzf three-0.187.0.tgz
npx esbuild@0.28.2 package/build/three.module.js --bundle --minify --format=esm --outfile=vendor/three/three.module.min.js
cp package/LICENSE vendor/three/
```

For r187 with esbuild 0.28.2, the SHA-256 of `three.module.min.js` is `07db7ffc6f3d0e7843bc4a66d2aa0fc2d749c1d632aec39ccab492f1535e6b9a`. To upgrade, change `0.187.0` to the new version (for example `0.188.0`). Then check the [migration guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) for changes to shader chunks, lighting or color handling. The scene uses custom shaders and `onBeforeCompile`.

## Rolling back

The original upload is commit `dfa829d`, the version before Pad 2 was added is commit `2dd257e`, the version before Starship's return is commit `c94b426`, the version before the realistic look is commit `f712562`, and the version before the skip button is commit `d6a06c6`. To restore just the original page:

```bash
git checkout dfa829d -- index.html
```

That version loads three r147 from jsDelivr, so it doesn't need `vendor/`. To undo the whole merge, revert it on GitHub or with `git revert`.

## Credits

- [three.js](https://threejs.org): MIT license, see `vendor/three/LICENSE`.
- Coastlines: [Natural Earth](https://www.naturalearthdata.com) 1:50m land (public domain), via the world-atlas package.
- Vehicle and site figures are approximate public values for Starship Block 2. The ship follows a timeline modeled on real test flights; the booster return is simulated.
