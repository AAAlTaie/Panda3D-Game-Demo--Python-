# Operation Broken Arrow

A 3D Top-Down AC-130 tower-defense mission built with Panda3D.

## Run

```
pip install -r requirements.txt
python game.py
```

## Controls

| Input        | Action                                      |
|--------------|---------------------------------------------|
| Mouse move   | Slew the aim reticle; the sensor follows it  |
| Left mouse   | Fire the active gun (hold for 25mm auto)     |
| 1 / 2 / 3    | Select 25mm / 40mm / 105mm                    |
| Z            | Cycle sensor zoom (zooms into your aim)      |
| [ / ]        | Slow down / speed up the orbit               |
| T            | Toggle IR / day sensor mode                  |
| B            | Toggle sensor gain (standard / high)         |
| Esc          | Quit                                         |

## Gunship realism

- The camera is a gimbal-stabilized sensor under the AC-130 that **locks onto
  wherever you're aiming** and eases to keep it centered, so zoom magnifies
  your target rather than the tower.
- The orbit starts slow; use `[` and `]` to tune the speed live, all the way
  down to a near-stationary hover if the circling bothers you.
- Rounds have real **time of flight** — fire, wait, then the impact lands. The
  105mm takes ~2.5s to arrive, so you must lead moving targets.
- Three guns: **25mm** (fast, low damage, overheats), **40mm** (punchy, short
  reload), **105mm** (huge damage, ~4.5s reload, longest flight time).
- The yellow **pipper** shows the computed lead point for the nearest threat —
  put your reticle on it to hit a mover. The green reticle is your boresight.
- Sensor overlays read out speed, altitude, heading, range, active gun, and
  zoom, mirroring a real gunship sensor feed.
- The scene renders directly to the window (no offscreen buffer), so the view
  always fills the screen with no letterboxing, mismatched edges, or culling
  artifacts. T switches IR / day scene tinting; B switches sensor gain.
- The sky is the provided cube map wrapped onto a seamless cylinder around the
  battlefield (corner-free, so no seam streaks), anchored to the world and
  following the sensor horizontally. Faces live in `assets/textures/sky/`.
- The base is populated with destructible buildings. Health bars over the
  tower and buildings stay hidden and only appear for a few seconds when that
  structure takes damage.
- Enemies spawn outside the base perimeter and advance inward. They pick the
  nearest structure within their attack range — a building or the tower — and
  shell it from a standoff distance; armored units engage from farther out.
- The AC-130 fuselage is hidden from the sensor camera (you're riding under it),
  and the near/far clip planes are set for clean depth precision.
- At the end of a run, on-screen **Play Again** and **Exit** buttons let you
  restart the mission or quit.

## Notes on the v4 scale-up

The battlefield was enlarged to radius 160, so the gunship orbit
(`GUNSHIP_ORBIT_RADIUS`, `GUNSHIP_HEIGHT`) and the weapon muzzle velocities were
scaled up to match — otherwise enemies attack from beyond the sensor's view and
round flight times balloon. If you rescale the field again, keep those in the
same proportion.

## Tuning

All gameplay values live in `config.py`. Notable realism knobs: `WEAPONS`
(per-gun ballistics: `muzzle_velocity` drives time of flight, plus damage /
splash / reload / heat), `FIRE_CONTROL_DELAY`, `CAMERA_ZOOM_FOVS`,
`SENSOR_FOLLOW` (how quickly the view eases onto your aim), `SENSOR_JITTER`,
`CAMERA_MOUNT_OFFSET`, and the gunship orbit (`GUNSHIP_ANGULAR_SPEED` default
plus `GUNSHIP_SPEED_MIN/MAX/STEP`, `GUNSHIP_ORBIT_RADIUS`, `GUNSHIP_HEIGHT`).

## Mission

Defend the central control tower through three escalating waves of infantry
and armored vehicles. The AC-130 orbits automatically; you only control the
guns. Score comes from kills, clearing waves, and a flawless bonus if the
tower is never touched.

- Win: survive all three waves.
- Lose: the tower's integrity reaches zero.

## Assets

- `assets/models/AC_130_model.glb` — gunship (provided).
- `assets/fonts/USAAF_Stencil.ttf` — HUD/screen font (provided).

Ground, reticle, tower, enemies, tracers and explosions are generated
procedurally, so the game runs with no further assets.

## Audio

Audio is currently stubbed. Every sound cue prints a `[AUDIO] ...` line to the
console instead of playing. All cues route through `audio.py::AudioStub`;
swap that class for a real `AudioManager`-backed implementation (same
`play` / `loop_start` / `loop_stop` interface) once sound files are available.

Cues emitted: `ac130_engine_drone`, `tension_music`, `fire_25mm`,
`fire_40mm`, `fire_105mm`, `select_25mm`, `select_40mm`, `select_105mm`,
`enemy_fire_infantry`, `enemy_fire_armored`, `tower_hit`, `building_hit`, `enemy_explosion`,
`infantry_death`, `vehicle_destroyed`, `building_destroyed`, `tower_destroyed`,
`wave_alert`, `wave_clear`, `thermal_toggle`, `sensor_zoom`, `mission_win`,
`mission_lose`.

## Tuning

All gameplay values (wave composition, weapon behavior, gunship orbit,
camera, colors) live in `config.py`. Two constants worth checking against the
final art: `GUNSHIP_SCALE` and `GUNSHIP_HEADING_OFFSET`, which set the size and
facing of the AC-130 as it orbits.