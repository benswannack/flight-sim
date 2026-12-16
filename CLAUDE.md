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
- Terrain: 36 km island, 600 grid (60 m cells), domain-warped fbm (`terrainFn`), baked sun shadows (`SHADE`, `shadeAt`), seabed under a transparent water sheet. The owner asked for regions, so it is laid out by fixed blobs in island coordinates: mountains north-west (to about 2300 m, snow), a tableland east (430 to 600 m, dry scrub, cut by sheer red canyons with floors at 70 m), wooded low hills south-west (nearly half of the 110,000 trees), open country in the middle, and a gorge on a fixed meandering north-south line about 2.4 km east of centre. `MESA` and `WOOD` hold region weights per grid point for colour and trees; `RIVER` marks water. Coast is a cliff where a noise field or the tableland says so (the island mask is made sharp there), a beach elsewhere. The airfield finder only searches the open middle; it lands near (-1860, 600) at 318 m, with a mountain valley starting 3 km north of the runway.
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
- `leaderOnRunway(spec)` parks a friendly 160 m ahead of the player on the runway; `autoTakeoff(ac, side)` flies it off. The leader rolls 1 s after the mission starts.
- The list is split by `group` into Skills and Missions (owner's structure); each group unlocks in its own order and Enter goes to the next in the same group.
- Skills: `solo` (Spitfire: take off, three circuit markers 1 km out, land and stop), `duel` (Hawk: one bandit with `ai.evader` and no ammunition, who only ever breaks, barrels, splits or valley-runs), `pair` (Hawk against two Hawks with `tricks`, the wingman in formation; guns only).
- Missions: `canyon` (Spitfire: both start 2 km down the runway; the leader takes off and rides `canyonRoute` on rails; 36 percent of the way along two enemy Spitfires on the same line come down from behind and above, the leader is killed by the clock once they have fired for 2.2 s, then they run down the canyon floor weaving, rubber-banded to the player; kill both before the line ends) and `display` (Hawk: a leader on a 42 km line of passes and turns over the airfield, six more held rigidly in an arrowhead by `slotRail`, smoke on; the player's slot is the stem, 34 m behind the leader; in position means within 28 m, and 60 percent of the display passes).
- Earlier versions and the owner's reactions: mission 1 too long (the circuit was 2.6 km wide); a tail-chase behind a gently circling friendly was too easy, then won in a minute in a valley, then too hard to stay behind in the canyon until rubber-banding (`paceSpeed`) and rails. The owner said missions felt plain and wants more happening; a six-minute mission is fine if there is always something to do.
- `canyonRoute(from)` finds the most shut-in cell within 9 km of the field on a 200 m grid and runs a shortest path to it where cost rises with the square of height, then smooths and re-spaces it at 150 m. On the regional island it drops off the runway end into a valley within 1 km and from 3.8 km runs 12 km through a mountain valley with a floor near 170 m and walls 400 to 1700 m above it.
- Rails: `makeLine(points, spec, maxBank)` rounds corners, eases heights to 35 m clear and no steeper than 1 in 6, and works out curvature and a speed limit per stretch. `rideLine(ac, line, { dist, pace, onEnd, offset })` flies an aircraft along it in place of the physics (`Aircraft.step` hands over to `ac.rail` while alive; a dead one falls under the physics). Bank is `atan(v^2 * curvature / g)` with half a second of anticipation, or from the real heading rate when `offset` moves it off the line (that is how the bandits weave). `startRail` joins an aircraft on from where it is. An autopilot on the physics was tried first for the canyon and always ended up too timid or in a wall.
- Enemies on rails need `ai.drone` so `aiUpdate` leaves them alone; `ctrl.fire` still fires their guns.
- Scripted checks, player moved by script: `canyon` ambush at 83 s, leader down at 98 s, bandits in the chase 72 to 123 m/s, bank to 76 degrees, never under 40 m above ground or 39 m from a slope; left alone they escape at 158 s; killing both by script wins. `display` 5:32 long, leader 105 to 135 m/s, bank to 57 degrees, lowest team aircraft 39 m above ground; held in the slot scores 100 percent and wins, held 60 m high scores 0 and fails. `duel`: the bandit spends his time in barrel, break and valley and never attacks; the scripted pilot crashed chasing him low, so whether he is fair to catch is unknown. None hand-flown. Smoke was seen in one still picture only; particles do not age in headless tests because `updateEffects` runs with rendering.
- After the island was rebuilt the same checks gave: `canyon` ambush 85 s, leader down 101 s, bandits never under 37 m; `display` 5:35, lowest team aircraft 39 m; `solo` markers by 88 s; arcade enemies glued-chased for 90 s stayed above 50 m. `duel`: the bandit opens with a break; the on/off scripted pilot shot him down in 18 s twice and crashed once, so he may be easy when he runs straight. The regions were checked in six still pictures. Frame rate with 110,000 trees is unmeasured.
- Owner found it "way too hard to stay at the same speed" in `display`. The leader now takes his speed from the player: the player's speed along the leader's heading plus 0.6 per metre the player is ahead of the slot (`m.along`, `m.ahead`), 80 to 200 m/s, changing at up to 22 m/s2, and not held to the line's bend speeds (`free` in `rideLine`). Scripted, with the player on the slot's line at 110, at 165, and swinging between 100 and 180 m/s: never more than 5 m off along the track, 100 percent in the slot. So the display now lasts 4:15 to 6:30 depending on the player's speed. Team aircraft only collide with the player inside 6 m (others 10 m). Not hand-flown.
- Test pilots that steer by on/off keys roll inverted or stall at low level; `mis2.js` in the scratchpad has a bank-to-bearing pilot (`fly`, `chase`) that works near the ground.

## Known gaps

- Frame rate on modest machines is unmeasured (about 1.5M triangles).
- Top speeds measured 5 to 8 percent under target in a crude test.
- Camera feel and grey-out were never checked visually.

## Open ideas (none started, owner has not chosen)

- Per-component damage
- More missions (ground targets, escort, missiles; none exist yet)
- Side-by-side comparison against JSBSim's F-16 flight model
