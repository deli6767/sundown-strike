# Sundown Strike — Team & Claude Handoff

## Repo & Live URL
- **Repo:** `https://github.com/deli6767/sundown-strike` (single-file WebGL2 game in `index.html`, branch `main`)
- **Live:** `https://deli6767.github.io/sundown-strike/`

## Lane Split
- **Greg & Hoppy (Gameplay & Content):** Combat tuning, missions, pilot leveling/XP & upgrades, 3D heightmap terrain, playable airports/runways (takeoff, landing, rearm & repair, ILS guidance).
- **Claude (Visual & UI Design):** Menu styling, HUD layout/typography/glass polish, shader lighting/materials, atmospheric visuals, and aircraft/airport visual detailing.

## Do Not Break (Locked Controls & Core Hooks)
- **Controls (user-locked):** Mouse steering stays; `Shift`/`Z` throttle; `T` thrust vectoring; `B` afterburner; `F` flares; `X` airbrake; `E` skip nuke cutscene; `L` toggle ILS runway guidance.
- **Core world coordinates:**
  - Main City: `[-2200, 0, 3200]`
  - Sea Fortress: `[900, 0, 9500]` (`FORT`)
  - **Sundown International Airport (`AIRPORTS[0]` / `SUN-INTL`, RWY 36/18):** `[2600, 11.4, 2400]`, North–South (`h: 0`), 2,600 m × 92 m
  - **North Airbase (`AIRPORTS[1]` / `NOR-AFB`, RWY 09/27):** `[1800, 11.4, 16800]`, East–West (`h: Math.PI/2`), 2,400 m × 92 m
- **3D Terrain:** `terrainHeight(x, z)` computes the continuous multi-biome heightmap (East Alpine Range + canyon, NW Volcanic Highlands, North Mainland Alps, South Headlands) and drives both `terrainMesh` and real terrain collision + GPWS `TERRAIN · PULL UP` warnings.
- **Runway Mechanics:** `onRunway`, `rwyStart` (`#rwyStartBtn`), and `ilsOn` (`KeyL`) handle runway spawns, smooth touchdown & rollout, automatic hull repair + weapon rearm, and rolling takeoff.
- **Shader Material IDs (`meshP`):**
  - `0` fuselage/default, `1` glass/canopy, `2` emissive/afterburner/lights, `3` dark metal, `4` buildings/windows, `5` city streets, `7` sand/rock, `8` grass/foliage, `9` neon, `10` concrete, `12`/`13` blinking beacons, `14` white markings/hulls, `15` tri-biome 3D terrain (sand → grass → cliff rock → snow), `16` runway asphalt.

## Coordination Tip
Pull `main` before pushing (or open a branch/PR) and append a short line under **Recent Changes** below when shipping a pass.

## Recent Changes
- **Phase 1 (Greg):** Fixed `skipNuke()` mission-end trap, shortened non-nuke win delay to 3s, overhauled gun range (2,650 m), smart-gimbal lead, segment hit detection, hitmarkers, target HP bars, and faster/wider missile lock.
- **Phase 2 (Greg):** Added real 3D heightmap terrain world (`terrainHeight` + `terrainMesh` + GPWS & terrain collision) and two playable airports/runways (`SUN-INTL` & `NOR-AFB`) with `RUNWAY START`, landing/rollout, auto rearm & repair, rolling takeoff, and `L` ILS approach gates.
- **IR Sun-Decoy (Greg):** Enemy & player heat-seeking missiles looking straight into `SUN` lose lock (`m.sunLured = true`) and arc toward the sun; decoying an enemy missile awards `+150` score + Wingman callout, and aiming a lock into the sun displays `☀ SUN GLARE · IR RISK`.
- **Phase 2 World Expansion #2 (Greg):** Added playable **USS Sundown (`CVN-77`) Aircraft Carrier** (`AIRPORTS[2]` at `[4800, 22.5, -2400]`) with 3-wire arrestor landing catch + steam catapult launch, 3-way `RUNWAY START` toggle (`OFF` / `SUNDOWN INTL` / `CVN-77 CARRIER`), **East Alpine Canyon Hydroelectric Dam** (`[11800, 5200]`), **NW Volcanic Radar Outpost** (`[-10800, 9400]`), and **Missions 11 (`Canyon Run`) & 12 (`Carrier Ops`)**.
