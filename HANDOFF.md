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
- **Phase 2 Pilot Progression (Hoppy):** Pilot leveling, XP, ranks & Hangar upgrades. The code landed inside `5711468`; this pass adds the XP hooks below and this documentation.

- **UI pass (Claude):** Glass menu buttons, highlighted selected mission, gradient TAKE OFF, soft title glow (CSS only; on branch `claude/cinematic`).
- **Menu & Hangar pass (Claude):** For Claude job 1 done: pilot card, hangar glass panel, track icons + 5-pip meters, buy button states (branch `claude/cinematic`).

## Pilot Progression, XP, Ranks & Hangar Upgrades (Hoppy)
Storage key: `localStorage['sundown_pilot_v1']`
```json
{ "xp": 0, "level": 1, "sp": 0, "kills": 0, "missions": 0,
  "up": { "air": 0, "gun": 0, "avi": 0, "ord": 0, "arm": 0 } }
```
- Levels 1–30. XP needed to go from level L to L+1 is `350 + 150*L` (`xpNeed(l)`). `pilot.xp` is lifetime XP; `pilotProgress()` returns `{level, into, need}`.
- 1 upgrade point (`sp`) per level gained (29 total at level 30).
- Ranks via `rankFor(level)`: 1 Cadet, 5 Wingman, 10 Maverick, 15 Ace, 20 Top Gun, 25 Phantom, 30 Sky Legend.

### XP awards: `grantXp(n, label)` and `killXp(target, kind)`
| Event | XP |
|---|---|
| Enemy jet killed by guns (`lastHit==='gun'`) | 140 |
| Enemy jet killed otherwise (missile, ally, blast) | 100 |
| Boss killed | 400 |
| Ship / SAM / flak site | 90 |
| Cruise missile | 120 |
| Drone | 40 |
| Kill while combo is 3 or more | +15 x min(combo, 8) |
| Mission complete | 350 |
| Nuke detonation on a won mission | 250 |
| Runway touchdown that rearms & repairs | 75 |
| CVN-77 carrier arrestor-wire landing that rearms & repairs | 100 |
| Enemy missile decoyed into the sun (Greg's `m.sunLured` hook) | 80 |

Targets carry `lastHit` (`'gun'`, `'missile'`, `'bomb'`) and `xpDone` so each kill pays once. Landing XP is paid inside the `rearmCd<=0` branch of the runway touchdown code, so the 15 s rearm cooldown also stops landing XP farming.

### Upgrade tracks: `UPG_TRACKS`, each 0–5 tiers, 1 SP per tier, read with `upg(id)`
| id | Track | Effect per tier |
|---|---|---|
| `air` | Airframe & Thrusters | +16 top speed (+14 more on afterburner), +0.10 speed response, +4.5% turn authority |
| `gun` | Vulcan Cannon | +2.5 gun damage (base 14), -5.5% gun cooldown (base .055 s), wider gimbal cone (`bestAim` -0.0016) |
| `avi` | Avionics & Radar | lock cone threshold -0.012, +7% lock range, +14% lock speed, sun-glare resistance on player missiles |
| `ord` | Ordnance Bay | +2 starting missiles, +36 missile top speed, +0.4 missile turn rate, -7% barrage recharge |
| `arm` | Armor & Countermeasures | +12 max hull, +1 starting flare, +1.2 HP/s regen after 6 s without taking damage |

Applied in `reset()` (`P.maxHp`, starting missiles, flares) and inline in the combat math. Runway/carrier rearm restores hull to `P.maxHp` and tops missiles/flares up to the upgraded loadout. "Reset Upgrades" refunds every spent point.

### IR Sun-Decoy hooks
- Greg's sun-decoy logic (`m.sunLured`, `☀ SUN DECOY!`, `☀ SUN GLARE · IR RISK`) is the only implementation.
- When an enemy missile is decoyed, Greg's +150 score stays and `grantXp(80,'SUN SPOOF')` is awarded. This replaces a call to `addXP`, which did not exist.
- Player missiles use sun cone `.978 + upg('avi')*.003`, so each Avionics & Radar tier makes the seeker harder to blind. The id was `av`, which no upgrade used.

## For Claude
Design pass targets for the Pilot Leveling / Hangar Upgrades UI. Gameplay hooks are done; the markup uses minimal inline styles on purpose, so restyle with CSS and avoid renaming these ids/classes (JS looks them up).

| Element | Where | Job |
|---|---|---|
| `#upgBtn` | `index.html` line 22, menu button row beside KEYBINDS / CONTROLS | Match the secondary menu button style. Optional small badge showing unspent upgrade points. |
| `#pilotLine` | line 23, under the menu buttons | Pilot card: level, rank, XP, points, kills, missions. Currently one dim text line written by `paintPilot()`. |
| `#hangar` | line 24, full-screen modal overlay | Backdrop blur / dim treatment. Clicking the backdrop closes it. |
| `#hangarCard` | built in `renderHangar()` (line 1022) | Modal panel: glass card, heading, rank + XP summary. |
| `.upgRow[data-track=air\|gun\|avi\|ord\|arm]` | `renderHangar()` line 1028 | One row per upgrade track. Add a 5-pip tier meter (text currently reads `n / 5`) and a track icon. |
| `[data-buy=...]` | line 1030 | Buy button; gets the `disabled` attribute when maxed or when points are 0. Style both states. |
| `#upgReset`, `#upgClose` | line 1031 | Footer buttons; Reset is the free respec. |
| Canvas XP bar + `LV n RANK` | `drawPilotHud()` line 1015, called from `hud()` | Drawn on the 2D HUD at top center. Restyle colors/fonts there. |
| Floating `+N XP (LABEL)` popups | `xpPops`, drawn in `drawPilotHud()` | Rise and fade. Gold `#ffe08a`. |
| `LEVEL UP! RANK: ... +1 UPGRADE PT` banner | `lvlBanner`, drawn in `drawPilotHud()` | 4 s banner. Good spot for a glow / scale-in. |

Notes: the title screen and Mission Complete screen share `#menu`, so `#upgBtn` and `#pilotLine` appear on both. Rank names: Cadet, Wingman, Maverick, Ace, Top Gun, Phantom, Sky Legend. Please push design work to the `claude/cinematic` branch.
- **Sky/Weather selector (`#skyBtn`)**: Match `#rwyStartBtn` pill styling on the menu (`SKY: SUNDOWN / TWILIGHT / NIGHT OPS / STORM SQUALL`). Mission 15 (`15  Blackout Raid`) auto-activates `NIGHT OPS` when starting from `SUNDOWN`.
- **Livery selector (`#liveryBtn`)**: Match `#rwyStartBtn` / `#skyBtn` pill styling on the menu.
- **Skirmish button (`#skirmishBtn`)**: Match `#freeFlightBtn` pill styling on the menu row.

## For Claude
Drop-in visual & UI polish jobs (token-efficient — jump straight to the listed symbols/IDs in `index.html`, push to `claude/cinematic`):
1. **Menu & Hangar UI pass:** Style `#menu`, `#missions`, `#upgBtn`, `#rwyStartBtn` (`RUNWAY START` now cycles 5 modes: `OFF`, `SUNDOWN INTL`, `CVN-77 CARRIER`, `NORTH AFB`, `SOUTH PORT NAS`), `#pilotLine`, and `#hangar` modal while preserving all button IDs and `sundown_pilot_v1` bindings.
2. **In-flight HUD polish:** Style the `KC-10 SKYHOOK` cyan bracket & mid-air refueling progress bar (`tanker.refuelT`), ILS runway approach boxes, `▲ TERRAIN · PULL UP ▲` GPWS warning, and `☀ SUN GLARE · IR RISK` indicator without moving mobile touch controls.
3. **3D world & aircraft visual polish (optional):** Enhance lighting/shading on the 4 playable landing zones (`SUN-INTL`, `NOR-AFB`, `CVN-77`, `SPN-NAS`) and `tankerMesh` (`KC-10 SKYHOOK`).
- **Mission 13: Ghost Corridor — Stealth Strike (Greg):** Added low-altitude & 3D mountain terrain-masked stealth mission (`stealth: true`) with 3 Early-Warning Radar Domes (`radarDomeMesh`, `kind:'radar'`), live HUD `STEALTH` detection bar (`stealthDet` / `stealthAlert` / `stealthMasked`), red radar coverage rings on the minimap, interceptor scramble on 100% detection, and `+1500` / `+300 XP` Ghost Bonus for clearing undetected.
- **Mission 14 (`14  Endless Ace`):** Added infinite wave survival (`endless: true`, Ace Boss every 3rd wave, `localStorage` `sundownBestWave`, `+200 XP` per wave clear), fixed Mission 13 Ghost Bonus XP hook (`grantXp`), and added ambient civilian airliners (`airTraffic`) cruising between `SUN-INTL`, `NOR-AFB`, and `SPN-NAS` with nav strobes.
- **Phase 2 Jets, SPW & Ace Medals (Hoppy):** 5 unlockable real-life jets, 4 special weapons, 13 ace medals (the 12 planned + `ghost_pilot`), merged with Claude's `claude/cinematic` glass Hangar pass (`77c071d`).

### Jets, Special Weapons & Ace Medals (Hoppy)
`sundown_pilot_v1` additions: `"aircraft": "f22"`, `"spw": "4aam"`, `"medals": { "<id>": true }`, `"cheatAll": false`. Old saves get these defaults on load.

| id | Jet | Unlock | Stats |
|---|---|---|---|
| `f22` | F-22A Raptor | Lv 1 | baseline, RCS 0.68 |
| `f14` | F-14D Super Tomcat | Lv 3 | spd 1.12, turn 0.95, gun 1.05, hull 1.20, +2 starting missiles |
| `yf23` | YF-23 Black Widow II | Lv 6 | spd 1.18, turn 0.96, lock 1.25, extra sun-glare resistance, RCS 0.55 |
| `su47` | Su-47 Berkut | Lv 9 | spd 1.03, turn 1.32 + TVC boost, gun 1.25, hull 1.05 |
| `su57` | Su-57 Felon | Lv 13 | spd 1.22, turn 1.18, gun 1.15, hull 1.25, lock 1.15, SPW cooldown 0.75, RCS 0.72 |

Multipliers stack on top of Hangar upgrades (`curJet()`), applied in `reset()` (hull, ammo), flight model (`wantSpd`, `auth`), gun damage, lock speed and player-missile sun cone. The CHAOS panel has **Unlock all jets & SPW** (`pilot.cheatAll`). Meshes: `jetMeshes` (line 532); F-22A uses the original `jet`, the others have distinct silhouettes (Tomcat swept wings, YF-23 diamond wing + V-tails, Su-47 forward-swept wings + canards, Su-57 trapezoid wing). Player draw uses `jetMeshFor(curJet())` and `curJet().tint`.

Mission 13 stealth: Greg's `avF` is now `Math.max(.4,1-upg('avi')*.08)*(curJet().rcs||1)*(ecmT>0?.35:1)`. The old `upg('av')` never matched a track, so Avionics now really lowers detection.

SPW (`SPW_LIST`): `4aam` 4AAM Multi-Lock (Lv 1, 6), `eml` EML Railgun (Lv 3, 8, 4,500 m, 220 dmg, pierces, +180 XP `RAILGUN KILL`), `faeb` FAEB Fuel-Air Bomb (Lv 5, 4, 320 m blast), `ecm` ECM Jammer Pod (Lv 7, 4, 6 s). Fire with `R` (bind `spw`, default `KeyR`) or the mobile `SPW` button. `fireSpw()`; ammo refills (`refillSpw()`) on every runway/carrier rearm (SUN-INTL, NOR-AFB, CVN-77, SPN-NAS) and on KC-10 SKYHOOK refuel. 4AAM queues missiles through `ultQ` with `src:'4aam'`; barrage missiles get `src:'barrage'`, and hits stamp `lastHit` so medals can tell them apart.

Medals (`MEDALS`, +250 XP once each, `awardMedal(id)`, banner `medalBanner`): gunslinger, solar_trickster, three_wire, touch_and_go, canyon_rat, carrier_ace, rail_sniper, multi_lock, untouchable, ace_in_a_day, boss_slayer, sky_legend, plus **ghost_pilot** (clear Mission 13 Ghost Corridor with zero radar alarms, awarded with the +300 XP Ghost Bonus).

## For Claude
New Hangar tabs and HUD from the jets / SPW / medals pass. Markup is minimal inline styles; Claude's glass Hangar CSS (`#menu #hangarCard`, `#menu #hangar button`) already applies to the new tabs and buttons. Don't rename these ids/classes.

| Element | Where | Job |
|---|---|---|
| `#hangarTabs` + `.hangarTab[data-tab=upgrades\|aircraft\|spw\|medals]` | `renderHangar()` line 1184, tabs at 1189–1191 | Tab bar. Active tab has class `active` (inline opacity 1 vs .55). Style as glass tabs. |
| `#hangarUpgrades`, `.upgRow`, `.ico`, `.pips` | lines 1194–1199 | Existing upgrade rows; Claude's icons and 5-pip meters are kept. |
| `#hangarAircraft`, `.acRow[data-ac]` (+ `.selected` / `.locked`), `[data-pick-ac]` | lines 1201–1205 | 5 jet rows with stat line. |
| `#hangarSpw`, `.spwRow[data-spw]` (+ `.selected` / `.locked`), `[data-pick-spw]` | lines 1208–1212 | 4 special weapon rows. |
| `#hangarMedals`, `.medalRow[data-medal]` (+ `.earned`) | lines 1216–1218 | Medal list, ★ earned / ☆ locked. |
| `#upgClose` | line 1221 | Footer close button on every tab. |
| HUD jet name + `SPW  <name>  x<ammo>  READY/CD` | `drawSpwHud()` line 1331, text at 1344 | Top-left canvas readout (x 22, y 46/64). |
| Cyan diamond 4AAM lock brackets + `4AAM` label | `drawSpwHud()` | Drawn around up to 4 multi-locked targets, `#3fe6ff`. |
| `ECM ACTIVE  n.ns` dashed ring | `drawSpwHud()` | Purple ring around screen center while jamming. |
| Railgun beam, FAEB | `drawSpwHud()` / `drawSpwWorld()` | Cyan-white beam line on HUD; FAEB uses `bombMesh` at 2.4x. |
| `MEDAL UNLOCKED: ... +250 XP` banner | `medalBanner`, `drawSpwHud()` | Gold banner at h*.3. |
| Mobile `SPW` touch button | touch button lists (draw + `touchBtn`) at w-222, h-150 | Match the other round touch buttons. |
| Jet silhouettes `jetMeshes.f14/.yf23/.su47/.su57` | line 535 | Polish distinct silhouettes: swept wings on F-14D, diamond wing + butterfly V-tails on YF-23, forward-swept wings + canards on Su-47, blended trapezoid wing on Su-57, plus liveries (Tomcat light grey, YF-23 charcoal/violet, Su-47 crimson-black, Su-57 silver-gold). |
| CVN-77 carrier model & deck crew polish | Greg's carrier geometry | Upgrade the CVN-77 model (sharper angled flight-deck markings, island radar mast, jet blast deflectors, parked jets, animated deck crew / catapult shooters with glowing marshaling wands) + airport ground crew & service vehicles around the Sundown Intl and North Airbase hangars. Greg's `0449571` already added a Nimitz-class pass, parked jets, tow tugs and color-coded crew, so build on that. |

### Greg — Free Flight Sandbox, Canyon Speed-Trial Gates & Mach-1 Sonic Boom
- Added `#freeFlightBtn` (`FREE FLIGHT`) beside `#skyBtn` on the main menu: launches Free Flight Sandbox with 0 initial enemies, 99 missiles, all 4 playable airfields + `CVN-77` carrier + `KC-10 SKYHOOK` tanker, `K` key to spawn an instant 4-bandit dogfight (or Ace Boss every 3rd press), and 8 glowing Canyon Run Speed-Trial Gates (`CANYON_GATES`) through the East Alpine Canyon with persistent best time (`sundown_canyon_best`) and `+150 XP`.
- Added real Mach-1 Sonic Boom (`P.spd >= 340` m/s): Prandtl–Glauert vapor cone burst, sonic boom thump, camera jolt, and cyan `M1.XX` supersonic readout next to `SPD` on the HUD.

### Hoppy — Tactical Wingman Commands, HUD readout fix & Mission 16 Operation Sundown
- **Wingmen (`VIPER-2`, `VIPER-3`):** `makeWingmen()` spawns both in every playable sortie (including Free Flight; not in Mission 9 Ground Salvo). Mission 13 keeps them on standby (`wingStandby`) until `stealthAlert`, then they join. Orders `1`–`4` (`Digit1`–`Digit4` / numpad, or mobile `WING` cycle button at w-294, h-210): `1` COVER form-up + intercept threats near the player, `2` ATTACK the player's `lock` (radio `VIPER-2: Fox 2 on your mark!`), `3` SEAD dives on SAMs, flak (`aa`) and ground/destroyer targets, `4` HUNT nearest air threats. `updateWingmen(dt)` replaces the old Mission 7 ally loop. Fire rate/damage scale subtly with Pilot Level; wingman damage marks `wingHit`, and `killXp` pays `+40 XP` (`WINGMAN ASSIST`) once per target plus a killfeed line.
- **HUD fix:** top-left jet/SPW readout now uses `spwHudY(h)` = `max(64, h*0.085+24)`, so it sits below the letterbox bars (`h*.085`) during takeoff intro, kill-cam slow-mo and the nuke scene.
- **Mission 16 (`16  Operation Sundown`, `finale: true`):** carrier launch off `CVN-77` unless Runway Start is `OFF` (then airborne). `setupFinale()` / `updateFinale(dt)` run 3 phases: coastal SAMs + flak + 3 destroyers (`kind:'ship'`), then 8 cruise missiles + 4 escorts over the bay, then Twin-Ace bosses `SOL-1` & `SOL-2` (`ace:true`, faster turns, `updateAceFlares` pops flares at incoming missiles). Clear awards `+600 XP` (`OPERATION SUNDOWN`) and medal `sundown_ace` (14 medals). Generic win checks skip `M.finale`.

## For Claude
Wingman HUD and Mission 16 hooks (minimal canvas text on purpose; restyle freely, keep the logic):

| Element | Where | Job |
|---|---|---|
| `SQUAD: [1] COVER  [2] ATTACK  [3] SEAD  [4] HUNT` order bar | `drawWingHud()` line 1425, text around line 1431 | Top-left, one line under the jet/SPW readout. Active order is cyan `#3fe6ff` with an underline; others dim. Shows `SQUAD: STANDBY` on Mission 13 before the alarm. |
| Cyan diamond ally markers `V-2` / `V-3` | `drawWingHud()` | World-space diamonds above each wingman, `#3fe6ff`. |
| Minimap wingman diamonds | `drawWingMap()` line 1434, called from the minimap plot block | Small cyan diamonds with `V-2`/`V-3` labels, clamped to the radar edge. |
| Mobile `WING` touch button | `touchBtn()` line 1574 and the touch draw list line 2324, at w-294, h-210 | Cycles orders 1→4. Match the other round touch buttons. |
| Top-left jet + SPW readout | `drawSpwHud()`, y from `spwHudY(h)` line 1436 | Moved down to clear the letterbox. Keep it below `h*.085`. |
| `OPERATION SUNDOWN · PHASE n/3 ...` | `drawFinaleHud()` line 1480 | Centered phase readout at `h*.135`, gold `#ffd27a`. |
| `SOL-1` / `SOL-2` labels | `drawFinaleHud()` | Orange labels above the twin aces. |
| Killfeed wingman lines `VIPER-2 ▸ KILL/ASSIST [WINGMAN] +40 XP` | `killXp()` line 1179 | Uses Smith's killfeed styling. |
| Mission 16 menu button | `MISSIONS` line 1091 | Appears in `#missions` automatically. |

### Greg — 3D Suspension Bridges, Bridge Run Stunt, Offshore Oil Rig & Mission 18 (`Bridgehead Strike`)
- Added **Sundown Bay Bridge** (`[200, 0, 2800]`, 2,200 m span, 260 m twin red towers, 105 m lit highway deck, smooth catenary cables) and **South Port Harbor Bridge** (`[-3600, 0, -6800]`, 1,400 m span, 230 m towers, 95 m deck).
- Added real **Bridge Run fly-under stunt**: threading under either bridge's center span (`5 m < y < deckY - 4`) awards `+200` score, `+120 XP`, chime, and a `VIPER-2` hype radio callout.
- Added **Offshore Oil Platform Complex** (`OIL_RIG = [-4600, 0, 8200]`) with 4 sea legs, double-deck steel superstructure, yellow derrick, H-marked helipad, and a live burning gas flare stack emitting fire + smoke particles.
- Added **Mission 18 (`18  Bridgehead Strike`)**: defend Sundown Bay Bridge and destroy SAMs, flak, patrol destroyers, and escort fighters staging out of the Offshore Oil Platform.

### Hoppy — Sortie Grades, Debrief Telemetry, Career Log & Named Rival Aces
- **Sortie telemetry:** `sortie` (reset by `sortieBlank()` in `reset()`) now tracks `sortieTime`, `shotsFired`, `shotsHit` (gun rounds fired / gun rounds that hit), `gunKills`, `mslKills` (missiles, barrage, bombs), `spwKills` (rail / FAEB / 4AAM), `wingAssists`, `sunDecoys`, `maxMach`, `bestStreak`, `acesDowned`. `tickSortie(dt)` runs once per `update()` while `state==='play'`.
- **Sortie Grade (`S`/`A`/`B`/`C`):** `computeGrade()` scores hull remaining (38), pace vs per-mission par `GRADE_PAR` (22), kill efficiency (12), gun accuracy (14, neutral if no gun fired), and bonus for best streak / sun decoys / rival ace (14). `S` needs ≥80 pts and ≥65% hull; `A` ≥64; `B` ≥46; else `C`. An `S` awards `+200 XP (S-RANK BONUS)`.
- **Best grade per mission:** `finishSortie(won)` runs when the end screen appears (line 2231) and stores the best grade in `sundown_pilot_v1.grades` keyed by mission index. `paintMissions()` appends a `.gradeBadge.gradeS|gradeA|gradeB|gradeC` span (`[S]`, `[A]`, …) to that mission's button.
- **Career log:** lifetime `sundown_pilot_v1.career` = `{totalFlightSec, totalShotsFired, totalShotsHit, maxMachEver, acesDowned}`, committed at the end of every sortie (win or death, including Free Flight).
- **Named Rival Aces:** roster `RIVALS` = `CRIMSON-1`, `VULTURE`, `MIRAGE`, `JACKAL`, `PHANTOM-X`, `VALKYRIE`. `maybeSpawnRival()` adds one (`rival:true`, `ace:true`, 260 HP, crimson tint, turn limit .95 vs .78 for aces, flare pops via `updateAceFlares`) on a 4+ kill streak while other enemies are still alive, max one per sortie, never in Mission 13 (`stealth`), Mission 9 (`groundCmd`) or Free Flight. Entry radio: `"CRIMSON-1: Let's see if you can keep up, rookie."`. Kill: `+350 XP (ACE BOUNTY: <CALLSIGN>)`, killfeed line `VIPER-1 ▸ <CALLSIGN> [ACE BOUNTY] +350 XP`, `career.acesDowned++`, and medal #15 `ace_hunter` (+250 XP).

## For Claude
Sortie grade / debrief / career / rival hooks (minimal inline + canvas styling on purpose; restyle freely, keep ids/classes):

| Element | Where | Job |
|---|---|---|
| `#sortieDebrief.sortieDebrief` | menu markup line 45, CSS lines 26–30 and 34 | Compact glass debrief panel under `#pilotLine`, shown only on Mission Complete (`showDebrief()` line 1410). |
| `#debriefGrade.debriefGrade.gradeS\|gradeA\|gradeB\|gradeC` | `showDebrief()` line 1413 | Big grade letter; S gold `#ffd27a`, A green, B blue, C dim. |
| `#debriefGrid.debriefGrid` + `.debriefCell` (+ `.debriefNote`) | `showDebrief()` lines 1413–1416 | 4×2 grid: Grade, Time, Gun Accuracy, Kills (Gun / Msl / SPW), Max Mach, Best Streak, Sun Decoys, Wingman Assists; note line shows hull %, best grade, rival ace downed. |
| `.gradeBadge.gradeS\|gradeA\|gradeB\|gradeC` | `paintMissions()` line 1222, CSS lines 31–32 | Best-grade badge `[S]`/`[A]`/`[B]`/`[C]` appended inside each mission button in `#missions`. |
| `#careerLog.careerLog` | `renderHangar()` medals tab line 1314, text from `careerLogText()` line 1418, CSS line 33 | One-row summary at top of Hangar MEDALS tab: `S-Ranks: X/<MISSIONS.length> · Aces Downed · Career Acc · Top Mach · Best Endless Wave · Best Canyon Time · Flight Time`. |
| Rival ace bracket + `◆ <CALLSIGN> ◆` / `RIVAL ACE` tag | `drawRivalHud()` line 1420, called line 2501 | Crimson `#ff2f4f` / gold `#ffd27a` corner brackets around the rival, gold callsign above, crimson `RIVAL ACE` below. |
| Rival killfeed lines | `maybeSpawnRival()` line 1385, `killXp()` line 1262 | `⚠ <CALLSIGN> ▸ RIVAL ACE ON SCOPE` on entry; `VIPER-1 ▸ <CALLSIGN> [ACE BOUNTY] +350 XP` on kill (boss/gold styling). |
| Save fields `sundown_pilot_v1.grades`, `sundown_pilot_v1.career` | `pilotDefault()` line 1235 | `grades`: mission index → best grade letter. `career`: `totalFlightSec`, `totalShotsFired`, `totalShotsHit`, `maxMachEver`, `acesDowned`. |
| Medal `ace_hunter` row | `MEDALS` line 1358 | 15th medal, "Shoot down a Named Rival Ace". |

### Greg — 3D Mountain Airbase Tunnel & Aegis Carrier Strike Group
- Added a **1,100 m fly-through Mountain Airbase Tunnel** (`[-200, 0, 14250..15350]`, 110 m wide, 118 m ceiling, armored concrete walls, steel blast ribs, glowing guide strips, and mountain overburden). Flying straight through triggers **`TUNNEL RUN! +350` / `+200 XP`** and a `VIPER-2` hype callout.
- Added **2 Aegis Guided-Missile Destroyers** (`DDG-88` & `DDG-91`) flanking `CVN-77 USS Sundown` with a live **2,400 m friendly naval SAM defense ring** that engages hostile aircraft straying near the carrier.
- Suppressed `PRESS N` nuke prompt during Free Flight Sandbox.

### Greg — Mission 22 (`Tunnel Strike`), 5-Act Campaign Chapters & `NEXT MISSION →` Flow
- Added **Mission 22 (`22  Tunnel Strike`)**: Ace Combat-style underground reactor finale! Clear outer mountain SAMs & escorts, dive into the 1,100 m Mountain Tunnel, destroy the glowing 3D **Underground Reactor Core** (`reactorMesh`, labeled `REACTOR`), and outrun a live **12-second Tunnel Collapse countdown** out the North Portal (`+4500` score / `+750 XP`).
- Added **5 Campaign Acts (`ACT I · SUNDOWN BAY` → `ACT V · FINAL SORTIE`)** displayed on every mission intro banner, plus a **`NEXT MISSION →` button (`#nextMissionBtn`)** on the victory screen for seamless back-to-back campaign progression.

### Greg — `SR-72 Darkstar` (6th Jet), Tower Buzz Stunt & Mission 23 (`Canyon Miracle`)
- Added **6th playable jet `SR-72 Darkstar`** (`jetMeshes.darkstar`, Lv 16, `1.48x` speed, `0.42x` RCS).
- Added **Tower Buzz Stunt** (`ATC_TOWERS` at `SUN-INTL`, `NOR-AFB`, `CVN-77` Island): high-speed flyby triggers `+250` / `+150 XP` and `"Negative, Ghost Rider, the pattern is full!!"` radio callout.
- Added **Mission 23 (`23  Canyon Miracle`)**: `2:15` timed canyon run with live `420 m` SAM ceiling enforcement, Dam Ventilation Shaft target, and 4-bandit 5th-gen egress ambush.

## For Claude
### Hoppy — Tactical Briefings, Difficulty Modes & Pilot Callsign
Gameplay hooks are done; markup uses minimal inline glass styles. Restyle freely, but don't rename these ids (JS looks them up).

| Element | Where | Job |
|---|---|---|
| `#briefingModal` | created in JS near the end of the script (around line 2961), appended inside `#menu` | Full-screen dim + blur backdrop. Clicking the backdrop closes it. |
| `#briefingCard` | inside `#briefingModal` | Glass card matching `#hangarCard`. |
| `#briefAct`, `#briefTitle`, `#briefText`, `#briefLoadout` | inside `#briefingCard` | Act banner + mission count, mission title, OVERLORD briefing text, callsign/jet/SPW/difficulty/par readout. |
| `#briefMap` | 260×180 canvas inside `#briefingCard` | 2D tactical map drawn by `drawBriefMap()` (around line 3006), animated threat pulse via `briefLoop()`. It is `position:static` so it doesn't inherit the full-screen canvas rule. |
| `#briefLaunch`, `#briefHangar`, `#briefDiff`, `#briefBack` | briefing footer | Launch (also `Enter`), open Hangar and return to briefing, cycle difficulty, back (`Esc`). |
| `#diffBtn` (class `diffBtn`) | menu button row after `#freeFlightBtn` | Cycles ROOKIE / PILOT / ACE / SUNDOWN; text color follows the difficulty. |
| `#skipBriefBtn` | menu button row after `#diffBtn` | Toggles `sundown_pilot_v1.skipBrief`. |
| `#callsignRow`, `#callsignInput`, `#pilotCardCall` | inserted under the `HANGAR` heading in `renderHangar()` (around line 3068) | Callsign input (uppercase, max 12) and `CALLSIGN · LV X RANK` pilot card label. |
| `#debriefDiff` | appended to `.debriefNote` in the debrief | Difficulty badge on Mission Complete. |
| HUD difficulty + callsign line | `drawPilotHud()` wrapper, top center at y 44 | Small colored `DIFFICULTY · CALLSIGN` text under the XP bar. |

`sundown_pilot_v1` additions: `"diff": "pilot"`, `"skipBrief": false`, `"callsign": "MAVERICK"`. Difficulty tuning lives in `DIFFS` (damage, enemy cooldown, XP, turn, speed, rival flare multipliers). New medal `sundown_survivor` uses optional `xp:300` on its `MEDALS` entry. `GRADE_PAR` now covers all 24 missions.

### Greg — `A-10C Warthog` (7th Jet + GAU-8 `BRRRRT`), US Navy LSO Carrier Grading & Live NW Volcano
- Added **7th playable jet `A-10C Warthog`** (`jetMeshes.a10`, Lv 4, `2.05x` GAU-8 cannon + custom low-frequency `BRRRRT` audio, `1.55x` hull, `+4` missiles).
- Upgraded `CVN-77` carrier arrestor landings with authentic **US Navy LSO Grades** (`_OK_ 3-WIRE` `+300 XP` through `4-WIRE CUT` `+100 XP`).
- Added glowing molten lava lake & live eruption ash/magma plumes to the **NW Volcanic Caldera** (`[-10480, 9120]`).

## For Claude
### Hoppy — Adaptive Soundtrack & Mission 25 `Sundown Protocol`
- **`#musicBtn`** — menu button appended to the button row after `#skirmishBtn`. Text is `MUSIC: ON` / `MUSIC: OFF`, with `aria-pressed`. Toggles `sundown_pilot_v1.music` (default ON when missing). Independent of global `M` mute. Safe to restyle; keep the id and the text prefix `MUSIC:`.
- **Mission 25** — `MISSIONS[24]`, flag `protocol: true`, `carrierStart: true`, listed as `25  Sundown Protocol` under `ACT V · FINAL SORTIE`. Briefing entry is `BRIEFINGS[24]` (OVERLORD text, `th` threat markers, `rt` route). Par time `GRADE_PAR[24] = 420`.
- **Mission 25 HUD** — `drawProtocolHud()` draws one centered line at `h*.17`: `SUNDOWN PROTOCOL · PHASE n/3 ...`. Restyle freely.
- **New medal** — `campaign_hero` (Campaign Hero, `xp:400`), 17 medals total.
- **Audio** — `bgm` engine schedules into its own `bgmGain` (0.16) connected to `master`, so `M` mute still applies. Modes 0–3 chosen by `bgmWantedMode()`. Debug: `window.__bgmDebug()`.
- **TDZ hardening** — `AIRCRAFT`, `SPW_LIST`, `MEDALS`, `DIFFS` now sit directly above the `pilot` (`sundown_pilot_v1`) load. Keep any new startup tables above that load, and don't add startup calls that read `pilot` before it.

## For Claude
### Hoppy — TLS Tactical Laser, LASM Anti-Ship Missile & Cinematic Photo Mode
- **`SPW_LIST`** now has 6 entries: `4aam`, `eml`, `faeb`, `ecm`, `lasm` (Lv 6, ammo 6, cd 2.4) and `tls` (Lv 10, ammo 5, cd 2.2). The Hangar `SPECIAL WEAPON` tab renders them from the list, so no new markup. `spwUnlocked()` still honors `pilot.cheatAll`.
- **TLS** — state `tlsBeam` (`{t,max,a,b,hits}`, null when idle). `updateTls(dt)` runs from `updateSpw`. Beam is drawn on the HUD canvas in `drawSpwHud()` as three stacked strokes (wide crimson glow, red mid, white core) from `project(tlsBeam.a)` to `project(tlsBeam.b)`, plus a small `TLS LASER x.xs` label at `h*.2`. Sound: `sfxLaser()`.
- **LASM** — state `lasms[]` (phases `drop` → `skim` → `pop` → `dive`) and `lasmLock` (current LASM target for the HUD bracket). `updateLasm(dt)` runs from `updateSpw`; the missile body is drawn in `drawSpwWorld()` with `bombMesh`. Impact `lasmImpact()` calls `explode(p,3.4)`, whose built-in blast damage is subtracted so the center hit totals 480. HUD: amber corner bracket + `LASM LOCK x.x KM`, and a small `LASM` tag over each missile in flight.
- **Killfeed** — `pushKillFeed()` labels `lastHit==='tls'` as `TLS LASER` and `lastHit==='lasm'` as `LASM`. `noteKill()` grants `+160 XP (LASER KILL)` for `tls`.
- **Photo Mode** — globals `photoMode`, `photoHideHud`, `photoYaw`, `photoPitch`, `photoDist`; `setPhoto(on)` enters/exits and restores the saved mouse steering. `camera()` returns the orbit camera first when `photoMode && state==='play'`. The frame loop skips `update`, timers and `tickPilot` while `photoMode` (audio untouched). `hud()` returns right after clearing when `photoHideHud`, otherwise draws the bottom hint pill. `Esc` exits Photo Mode instead of pausing. Reset clears `photoMode`. Restyle the hint pill freely; keep `O`, `H`, `Esc` behavior.
- **Reset** also clears `tlsBeam`, `lasms`, `lasmLock`.

## For Claude
### Hoppy — Phase 2 Endgame Campaign (Missions 26–28), Ace Medals #18–#20 & Live 3D Hangar Showcase
- **Missions** — `MISSIONS[25..27]`: `26  Stratosphere` (`stratosphere:true`), `27  Iron Armada` (`ironArmada:true`, `ground:true`), `28  Ace of Aces` (`aceSquad:true`). `actFor()` returns `ACT VI · ENDGAME` for index >= 25. Briefings are `BRIEFINGS[25..27]`; the Mission 26 text contains `{CS}`, replaced with the callsign in `paintBriefing()`. Par times `GRADE_PAR[25..27] = 240, 330, 260`.
- **Endgame logic** — `setupEndgame()` is called at the end of `reset()`; `updateEndgame(dt)` runs after `updateProtocol`; `drawEndgameHud()` draws one centered status line at `h*.17`. State lives in `endgame` (`paid`, `escaped`, `tauntT`, `strato`...). ICBMs are enemies flagged `icbm:true` (drawn with the missile mesh, moved by `updateIcbm`). Squad aces are `rival:true, squad:true`. Win checks for these three missions are excluded from the generic air/ground win branches so each mission decides its own clear in `updateEndgame`.
- **Stratosphere sky** — post shader uniform `strato` (0..1), fed by `stratoAmount()`. Only Mission 26 raises it, based on altitude above 2,800 m.
- **Medals** — `star_interceptor`, `fleet_breaker`, `ace_of_aces` appended to `MEDALS` (20 total). No new markup.
- **Hangar showcase** — `#hangar` is the Hangar modal (there is no `#hangarModal`). `openHangar()` adds `.hangarShowcase` to `#hangar` and `.hangarShowcaseOpen` to `#menu` (fades the menu siblings, hides the briefing). The MutationObserver on `#hangar` removes the menu class on close. `camera()` returns `hangarCamera(dt)` while `hangarShowcaseOn()`; it eases from the current camera into a slow orbit, offsets the look target so the jet sits right of the card on wide screens, and guards against non-finite values. When the showcase ends, `camEye` is reset so the gameplay chase camera doesn't jump. The player jet is always drawn during the showcase. `#hangarLiveryBtn` in the AIRCRAFT tab forwards to `#liveryBtn`. Showcase CSS is at the top of the `<style>` block (`#menu #hangar.hangarShowcase...`). Restyle freely; keep the class names.

## For Claude
### Hoppy — Phase 2 Night-Ops (FLIR/NVG), Missions 29–30 Campaign Finale, Completion Tracker & Save Codes
- **Optics key is `8` (`Digit8`).** `N` = Nuke, `V` = look-back, `G` = bomb, and `I` = Greg's Airshow Smoke Pods, so no letter key is free. `OPTICS_KEY='Digit8'`; the handler ignores it if a user rebinds something to `Digit8` (`opticsKeyFree()`). Mobile touch button `OPTIC`. CONTROLS lists `8`.
- **Optics** — `opticsMode` 0/1/2 = NORMAL / NVG GREEN / FLIR WHITE-HOT. `cycleOptics()` toggles classes `opticsNvg`/`opticsFlir` on `#gl` (CSS filters) and `#opticsFx` (scanlines/vignette overlay inserted before `#hud`). `drawOpticsHud()` draws the thermal markers and the top-right pill, and resets to NORMAL on menu/menu_end. Declared with `var` because the startup `reset()` runs before this block.
- **Missions** — `MISSIONS[28]` `29  Night Watch` (`nightWatch:true`), `MISSIONS[29]` `30  Sundown Zero` (`sundownZero:true`, `ground:true`). `actFor()` returns `ACT VII · NIGHT OPS FINALE` for index >= 28. `BRIEFINGS[28..29]`, `GRADE_PAR[28..29] = 280, 300`. `setupNightOps()` runs after `setupEndgame()` in `reset()`; `updateNightOps(dt)` after `updateEndgame`; `drawNightOpsWorld()` / `drawNightOpsHud()`. Both missions are excluded from the generic air/ground win checks and from `rivalAllowed()`. State: `nightOps` (convoy, base, wave) and `zeroOps` (phase, vent, damPos). `ZERO_CEILING=380`. New meshes: `damMesh`, `convoyTruckMesh`.
- **Medal** — #21 `sundown_zero` appended to `MEDALS` (21 total).
- **Hangar** — `completionHtml()` is inserted under the career header (`#campaignCompletion`). `#exportSaveBtn` / `#importSaveBtn` sit in the footer next to CLOSE and are wired by `bindCareerTools()` at the end of `renderHangar()`. `exportSaveCode()` / `importSaveCode()` / `applySaveCode()` handle `SDS1-` base64 codes with the same sanitizing as the pilot load.
- **Phase 2 Night-Ops & 30-Mission Finale (Hoppy):** FLIR/NVG optics on `8`, Missions 29 Night Watch & 30 Sundown Zero, medal #21 Sundown Zero, Hangar completion tracker and SDS1 save export/import.
