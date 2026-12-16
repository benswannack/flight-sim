# Flight sim

An original browser combat flight sim in three.js, in the spirit of 2000s flight sims. The whole game is `index.html`.

## Goal

- Plane handling that is semi-realistic and feels good. The owner judges by feel and has said handling felt "toylike, not weighty"; GTA V plane physics were cited as fun.
- Flying any plane should be fun and feel fast, including slow ones like the Spitfire.
- Interesting missions that need handling skill, dogfighting and different weapons.
- Stay original: no recreation of a specific existing game's name, liveries, levels, art or music.

## Working with the owner

- The owner is not a game developer. Explain in plain terms.
- Reports lead with a one or two sentence summary, then what needs their attention. Keep them short.
- They cannot see a cloud preview. Say when something is pushed and worth pulling to fly locally.
- You cannot fly it. Verify with scripted numbers and say plainly that hand-flown feel is unverified.
- Code comments explain why, not what. Commit titles are short sentence case.

## Run and test

- No build. `python3 -m http.server 8765`, open `http://localhost:8765`. three.js r160 loads from unpkg through an importmap.
- `window.sim` exposes `TUNE`, `sound`, `PLANES`, `choose`, `player`, `enemies`, `game`, `simulate`, `groundAt`, `resetGame`, `spawnWave`, `keys`, `toggleGear`, `AIRFIELD`.
- Step physics with `sim.simulate(1/60)` in a loop; requestAnimationFrame does not run in real time in a hidden or headless page. Set `sim.sound.muted = true` while testing.
- For handling changes, measure all three planes: takeoff time, touchdown sink against `gear.maxSink`, slip angle, speed bleed in a turn, idle sink rate.
- Also run the abuse cases for 16 s each: full pull with full roll held, full pull with roll reversed every 2 s, a full-pull loop. AoA must stay under `wing.stall` and nothing may spin.
- Headless: unpkg is blocked in the cloud sandbox, so `npm i three@0.160.0` and serve it through a Playwright route for `https://unpkg.com/**`.
- Live at https://benswannack.github.io/flight-sim/ (GitHub Pages from `main`); a push to `main` is a public release. The owner has said to always push finished work to `main` without asking.

## Architecture

- Custom 6-DOF rigid body, 120 Hz substeps, per-surface aerodynamics (two wing halves, tail, fin), stall blend, induced drag.
- Body axes: forward -Z, right +X, up +Y. Inertia is `sp.I = [pitch, yaw, roll]`.
- Fly-by-wire pitch-rate PI loop (`PITCH_KP` 1.3, `PITCH_KI` 6, `PITCH_LEAD` 0.05) with g command and AoA/g soft limits. A bank term makes hands-off flight carry 1 g only, so a banked plane left alone sinks.
- Planes are data in `PLANES` (`f16`, `a10`, `hawk`, `spitfire`). `derive()` gets lift slope from aspect ratio and solves drag from top speed through `sp.thrustAt`. `deriveGear()` handles nose-wheel and taildragger (`sp.sitPitch`). Propeller thrust is `min(static, eta*power/V)`.
- Terrain: 36 km island, 600 grid (60 m cells), domain-warped fbm with river valleys (`terrainFn`, `RIVER`), auto-sited airfield, baked sun shadows (`SHADE`, `shadeAt`), seabed under a transparent water sheet.
- Models are built in `makeModel` from `loftGeo` (fuselages from cross-section stations) and `plateGeo` (wings, tails, fins cut from outlines). `planeSkin` paints three canvases per type (top, underside, side) with camouflage, panel lines and markings; wings read the plan views, fuselages and fins the side view. Enemies get a desert scheme with red-and-yellow roundels. Side lettering uses mirror-symmetric characters because both sides share one picture.
- Models: gear legs swing on pivots (`gear.fold`: fwd, aft, out, fixed), driven by `ac.gear` in `updateCamera`. The Spitfire's tail wheel is fixed.
- Moving surfaces are hinged cut-outs listed in `userData.moving` with a mix of flap, roll, elev and rud. Ailerons and rudder follow `ac.stick`; elevators follow `ac.elev`, the smoothed fly-by-wire tail command. The F-16 has flaperons and an all-moving tail.
- The owner calls all moving wing surfaces "flaps". Landing flaps still lower with the gear on G because the physics ties flap lift to `ac.gear`.
- Rendering: ACES tone mapping, sky-dome shader, instanced billboard clouds, blob shadows, air streaks, speed cues scaled by `sp.vRef`.
- `TUNE` / `TUNE_DEFS` drive a live slider panel (T key), saved to localStorage `flightTune2`. Includes camera sliders plus `pitchSnap`, `rollSnap`, `rollInertia`, `sink`, `skid`, `gust`, `carry`, `grip`, `camWeight`.
- Camera: C cycles chase (two-stage follower), locked behind (rigid, `game.camLock`) and cockpit. Grey-out vignette, touchdown thump, wingtip vapour.

## State of handling (scripted results)

- Turns sink and skid (adverse yaw, weaker yaw damper, less side area); hard turns bleed speed through AoA drag.
- Idle throttle adds drag; gear drag raised; ground cushion in the last 14 m gear-down; low-altitude attitude cap and no-climb-at-idle rule stop flare ballooning.
- All three planes survive an idle approach with no flare, a held full flare, and rough air. Touchdown sink 1.6 to 5.9 m/s against limits 6.5 to 8.5.
- Takeoff: F-16 10.1 s, A-10 19.3 s, Spitfire 15.2 s.
- An AoA approach trim was tried and removed: it caused porpoising.
- Departure fix: the AoA limit is measured from `sp.alphaStall` (`wing.stall - wing.inc`). Before, the Spitfire's 2 degrees of wing incidence let full pull hold the wing past the stall, and pull plus roll became an unrecoverable flat spin.
- Rear-fuselage crossflow (`sp.aftArea`, quadratic in sideslip) restores the nose once the fin stalls. Adverse yaw is sized by `sp.finAuth`. Roll authority drops up to 35 percent near the AoA limit (`ROLL_AOA`).
- The AoA limiter is soft: full pull settles `pitchRate / AOA_GAIN` above `alphaLim`. With gain 10 that was right at the stall, and a held flare dropped a Spitfire wing in 16 of 24 landings. Now `AOA_GAIN` 20 and `AOA_MARGIN` 0.08: 24 of 24 survive. Spitfire peak turn is 4.6 g (was 5.3).
- Landing tests must be repeated with different `player.gustT` values; a single run hides rough-air luck.
- Main-wheel brakes are balanced left against right on yaw rate (`BRAKE_BAL`), steerable with rudder. Before, braking the Spitfire from landing speed swung it 49 degrees (ground loop); now 1 degree. Full landings with braking: Spitfire 23 of 24, F-16 and A-10 24 of 24; the one failure was a wingtip strike at touchdown with sideways drift.
- Spitfire main wheels are 3.0 m apart (real: 1.7 m), at the owner's suggestion. In 96 sloppy landings (fast, 8 degrees of bank, 4 m/s drift, with and without flare and brakes) it tipped onto a wingtip 18 times at the real width and never at 3.0 m.
- A rudder interconnect for rolling about the flight path was tried and removed: it made Spitfire reversals worse.
- Full-stick reversals at full pull still slide 23 to 27 degrees for a moment on all three planes, mostly from rolling about the nose at high AoA.
- Owner feedback after missiles: jets not snappy enough, no sense of momentum on release (especially rolling out of a turn), wants tighter turns; "a really fast heavy machine", not "a particle that goes in straight lines".
- Roll is now a rate command (`ROLL_FB` 2, aileron over-deflection capped at `ROLL_MAX` 1.7). Time to 90 percent roll rate: F-16 0.42 s (was 0.92), A-10 0.27, Spitfire 0.17. After a 1.2 s roll the F-16 coasts 39 degrees on release (was 103). Hands-off bank creep is gone.
- Pull eases off slowly on release (`TUNE.carry`, "Follow-through"): the nose keeps coming round for about 0.3 s (was 0.07). A quick pitch tap now moves the nose 7 to 9 degrees (was 3.7), which may hurt gun aiming.
- `GRIP` 0.35 with `TUNE.grip` adds wing lift in the upper AoA range without extra drag, off with the gear down (it made the flare float). AoA drag in hard turns cut from 1.1 to 0.7. Steady pull at cruise: F-16 7.2 g and 19 deg/s (was 5.6 and 13), A-10 3.5 g (2.8), Spitfire 4.7 g (3.7).
- After these: no spins and AoA under the stall in all abuse cases, but scissors slip peaks rose to 28 to 34 degrees. Held-flare landings: Spitfire 24, F-16 20, A-10 21 of 24, the rest overran rather than crashed. One valley-running enemy in nine flew into the ground.
- Owner then reported the nose "bouncing around its yaw axis" in tight turns and after rolling out, and pitch "a bit too fast". Measured: after a roll-out the nose wagged four or five times (F-16 yaw rate up to 42 deg/s, slip -16 then +8 degrees). `YAW_DAMP` 4 now damps the quick part of the yaw rate (`ac.yawSlow` is the slow part, left alone): one swing, peak 13 deg/s. Scissors slip peaks fell to 18 to 27 degrees.
- Pitch slowed: onset rate 3.5 (was 5), `limits.pitchRate` cut by a quarter. Peak nose rate F-16 27 deg/s (was 35); steady turn rate unchanged. Held-flare landings 20 to 21 of 24 on all three, the rest overruns.
- Owner found that pitch too slow and asked for the middle: onset 4.25, `limits.pitchRate` halfway back (F-16 0.53, A-10 0.4, Spitfire 0.61).
- Enemy AI (`aiUpdate`) is a small state machine in `e.ai.state`: attack, break, valley, zoom, extend, flee. `ai.nerve` is the damage share at which a pilot panics for good: he flees low, fires wide from too far, freezes now and then, and only looks 2 s ahead for terrain. `lowGround` picks the lowest ground ahead, which is what valley running is. `chatter` shows radio calls. Enemy bullet damage is 0.35 of the player's.
- AI scripted checks: a player glued 350 m behind an enemy makes it break and then run a valley at about 100 m AGL (panicked: 15 to 75 m) for a minute without hitting the ground. Time to kill a player who never evades is unchanged (19 to 34 s). A real two-sided dogfight has not been scripted.
- Weapons beyond guns live in `STORE`, `launch`, `dropFlare`, `fireStores`, `updateStores`, `updateLock`. F fires, X drops flares. F-16 and A-10 carry 4 heat-seeking missiles and 30 flares; the Hawk and Spitfire carry neither. Each plane's load is `stores` and `flares` in `PLANES`.
- Missiles need a lock (`LOCK_TIME`, first 1.2 s inside a 0.22 rad cone, slower from the front), steer by proportional navigation and have a proximity fuse. Each flare has a chance to pull each inbound missile off: less in afterburner, from dead astern or in the last 350 m, more at low throttle. A fooled missile never reacquires. Missile damage to the player is 0.6 of the damage to enemies.
- Enemy jets carry 2 missiles and 6 flares. They fire after holding the player near the nose (`ai.lockT`), and break and flare after a reaction delay when one is inbound (`ac.inbound`, `ai.seenT`). `ai.drone = true` is a test hook that leaves an enemy's controls alone.
- Missile scripted checks: player missiles hit a non-defending target 8 of 8 from 1500 to 3500 m; against a defending AI 2 to 7 of 8. An enemy missile from 1800 m behind hits a player flying straight 10 of 10, with flares only 5 to 6, with flares plus a break turn at low throttle 3 to 4, a break turn without flares 10 of 10. Rockets hit a straight target at 300 to 600 m 3 of 6. HUD lock and warning symbols were never checked visually.
- Owner found missiles too easy and guns too hard. Missile damage is now 70 (was 110: one missile no longer kills an F-16), `LOCK_TIME` 1.6 s, enemies carry 8 flares. Against a defending AI the player's missiles now hit 1 to 5 of 8.
- Guns, measured before: at 700 m a 0.7 degree aim error missed completely, and the lead marker ignored the target's turn so it sat behind a manoeuvring enemy. Now `aimPoint` adds the target's acceleration (`ac.acc`) for the player; `gunAssist` bends the player's rounds 75 percent of the way onto the lead point when the nose is within `GUN_ASSIST` 0.055 rad of it and the target inside 1300 m; player gun damage is times `GUN_BOOST` 1.3. The lead ring turns green and grows while the assist has a target. At 700 m a 1.5 degree error now lands most of a burst on jets; the Spitfire's slower rounds still need under about 1 degree. `sim.gun(assist, pull, boost)` sets these for tests.
- Owner said guns "did not feel easier". A scripted sloppy pilot (keyboard-style on/off inputs, 0.25 s reaction lag, `fight.js` in the scratchpad) fires with 5 to 8 degrees of aim error, well outside the first 3 degree assist. `GUN_ASSIST` is now 0.09 rad with `GUN_PULL` 0.8. In four 120 s fights that pilot got 0 to 1 kills with the old guns, 3 of 4 in both with the first assist, and now 3 of 4 in the A-10 and 4 of 4 in the Spitfire with far less trigger time; the scripted pilot cannot hold the F-16 in range, so the F-16 is unmeasured.
- Owner then found guns "a bit easy" and the green ring unclear, since shots could still miss while it was green. Owner's rule: green means likely to hit, the green zone is smaller than the assist, and the assist may start before it. Now `GUN_ASSIST` 0.07, `GUN_PULL` 0.7, and both only inside `gunRange` (0.75 s of bullet flight). The lead ring is drawn at the size of `gunZone` (the nose error that still lands inside the target, wider at close range) and turns green when the gun cross is inside it. The gun cross is projected at the nearest enemy's range so it lines up with the ring from the chase camera. Scripted: at 0.5 and 0.9 of the zone a 1 s burst hits at every range tried, at 1.3 it mostly misses.
- Hawk T1 added at the owner's request: dark navy blue, one 30 mm cannon, no missiles or flares (`stores.type` 'none'). Spitfire rockets removed at the owner's request; the rocket code in `STORE` is unused. Hawk scripted: takeoff 21 s, steady pull 5.6 g at 177 m/s, no spin in the abuse cases, held-flare landings 21 of 24 with the rest overruns. Its main gear folds outward (real: inward) because `gear.fold` has no inward option.
- The start screen shows a build label under the title; change it when a release needs to be told apart from a cached page.
- Also in place: strong wheel brakes (B), pause and audio suspend on window blur (P to continue), rearm after landing, enemy AI waves.

## Modes, missions and saves

- The start screen has two tabs. Arcade is the endless waves with any plane (`game.mode` 'arcade'). Missions is a fixed list flown in order (`game.mode` 'mission', runtime state in `game.m`). The controls list is folded away under "Controls".
- `MISSIONS` entries are `{ id, name, plane, start, brief, setup(m), update(m, dt) }`. `startMission(id)` resets the world and calls `setup`; `missionUpdate` runs `update` each step while `game.state` is 'play'; `missionEnd(m, win, text)` sets 'won' or 'failed'. Enter retries, or goes to the next mission after a win. `m.objective`, `m.progress` and `m.nav` (with `m.navLabel`) drive the HUD line, bar and waypoint diamond.
- Progress is saved in localStorage `flightProgress1` as `{ done: { id: { best } } }` (best time in seconds). A mission unlocks when the one before it is done. Nothing is saved mid-mission.
- Friendly aircraft are `friends` (`new Aircraft(spec, false, true)`): normal paint, blue HUD box, stepped and hit like any aircraft, flown by `f.auto(f, dt)`. `gentleFly` banks toward a heading and holds a height; `cruiseFly` and `flyDir` steer along a direction; `formFly` holds a slot on a leader. Enemies can be given `ai.target` (attack that aircraft instead of the player), `ai.form` (hold formation on a leader until within 2600 m of the target) and `ai.tricks` (adds barrel and split states when threatened).
- `valleyRoute(rank)` walks low ground from the far end of the runway for several first headings and ranks the routes by how high the ground stands 800 m either side; rank 0 is the deepest valley, rank 1 the runner-up. The airfield sits on a plateau at 229 m; both routes drop to a floor near 50 m with walls 100 to 240 m above it. Waypoints sit 120 m above the floor.
- `leaderOnRunway(spec)` parks a friendly 160 m ahead of the player on the runway; `autoTakeoff(ac, side)` flies it off. The leader rolls 1 s after the mission starts.
- The four missions, from the owner's ideas: `solo` (Spitfire: take off, three circuit markers, land and stop), `tail` (Spitfire: both start 2 km down the runway; a friendly Spitfire takes off just ahead and flies `canyonRoute` once at 0.85 of cruise; hold 60 to 250 m behind him with the nose within 14 degrees for 60 s, counted only once he is below the plateau and running back at half speed while off him; fails if he is hit, lost, or reaches the end of the route, where he is removed from the world because the autopilot cannot turn round or climb out there), `ambush` (Hawk: the leader takes off and flies `valleyRoute(1)`; a bandit with `ai.target` on the leader spawns 45 percent of the way along; the leader is killed by script if the bandit has not done it within 22 s; then kill the bandit), `pair` (Hawk against two Hawks with `tricks`, the wingman in formation; guns only).
- Owner feedback on the first version: mission 1 too long, mission 2 (then an air start in a Hawk behind a gently circling friendly) too easy; missions must reach the fun part (takeoff, landing, valley) quickly. The circuit was 2.6 km wide with markers 4 km out; it is now 1 km wide.
- `canyonRoute(from)` finds the most shut-in cell within 9 km of the field on a 200 m grid and runs a shortest path to it where cost rises with the square of height, then smooths and re-spaces it at 150 m. From the runway end it is about 15 km: off the plateau edge into a lake basin (floor 50 m), then west and north through a winding canyon with a floor near 120 m and walls 400 to 950 m above it. The east trench 1.5 km from the runway is not used.
- Owner on the second version of `tail` (valley back and forth, 100 to 500 m, 40 s): won in a minute, still too easy, wants hard terrain "really fast", and to be closer for longer. The first route had 4 km of open plateau before the valley and the clock ran during the climb-out.
- `gentleFly` takes `maxSink` and `look` (seconds of terrain look-ahead; 1.3 in the canyon so he is not lifted out at every bend), compares bank as a sine (before, a `maxBank` of 1.0 meant 90 degrees), and flattens the bank when more than 25 m below its floor. Route followers count a marker flown past as reached; without that the ambush leader circled one marker for good.
- Mission scripted checks: `solo`: a scripted pilot is through the last marker 88 s after brake release (landing not scripted), arriving fast and 1.6 km from the threshold. `tail`: leader airborne at 20 s with no runway drift, below the plateau at about 42 s, end of route at 148 s, lowest 38 m above ground, bank up to 66 degrees, 68 to 102 m/s. The scripted pilot never held him more than 9 s under looser rules and scored 0 under the current ones, so whether a person can pass is unknown. `ambush`: leader airborne at 25 s, lowest 93 m, ambush at 78 s, leader down at 98 s, scripted pilot then won 3 of 4. `pair`: wingman holds 50 to 75 m from the leader, a glued attacker makes the leader barrel and valley-run for 90 s without crashing, the scripted pilot wins in 33 to 51 s taking 0 to 84 damage, so it may be too easy. None hand-flown.
- Owner on the canyon version: too hard to stay just behind him, asked for rubber-banding (he should speed up gently when caught). `paceSpeed(ac, want, lo, hi)` now sets both leaders' speed: the player's speed plus 0.2 m/s per metre the gap is under `want` (150 m in `tail`, 250 m in `ambush`), eased over a second or two, limited to `lo` and `hi` shares of cruise. In the canyon the top is 0.98 of cruise: at 1.08 he flew into a wall. Scripted with the player held at a fixed gap: leader 65 to 84 m/s with the player 400 m back, 86 to 102 at 150 m, 102 to 114 when crowded, alive to the end of the canyon in each.
- Owner asked why the leader could not fly fast in the canyon (answer: `gentleFly` banks at most 66 degrees and does not slow for bends), then suggested a scripted, deterministic path. A bolder autopilot with per-bend speed limits was tried first and still hit a wall. Now `startRail(ac, route, pace, onEnd)` puts the `tail` leader on a fixed line once `autoTakeoff` is done: a spline through the route, corners rounded, heights smoothed to at least 35 m above ground and never steeper than 1 in 6. `Aircraft.step` hands over to `ac.rail` instead of the physics. He banks by `atan(v^2 * curvature / g)` up to 76 degrees with half a second of anticipation, and slows for bends and crests. `paceSpeed` top is now 1.25 of cruise. `gentleFly` is unchanged and still flies the `ambush` leader.
- Rail scripted checks, player held at a fixed gap and speed: leader mean 68 m/s with the player 400 m back at 80 m/s, 95 with the player at 150 m and 100 m/s, 118 (peak 138) when crowded at 135 m/s; never under 40 m above ground or 40 m from a slope to either side, bank up to 70 degrees, turns up to 3.8 g, climb or dive up to 24 m/s, no position jump at the hand-over. The scripted free-flight pilot now holds him 19 to 43 s of the 60 (was 0 to 9), still failing. Not hand-flown; one still picture of him in the canyon was looked at, the banking in motion was not.
- Test pilots that steer by on/off keys roll inverted or stall at low level; `mis2.js` in the scratchpad has a bank-to-bearing pilot (`fly`, `chase`) that works near the ground.

## Known gaps

- Frame rate on modest machines is unmeasured (about 1.5M triangles).
- Top speeds measured 5 to 8 percent under target in a crude test.
- Camera feel and grey-out were never checked visually.

## Open ideas (none started, owner has not chosen)

- Per-component damage
- More missions (ground targets, escort, missiles; none exist yet)
- Side-by-side comparison against JSBSim's F-16 flight model
