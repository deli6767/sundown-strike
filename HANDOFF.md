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

- **Phase 2 Infinite Replayability (Hoppy):** Custom Skirmish Builder (`#customSkirmishBtn` + `#skirmishModal`), 3 rotating Live Ace Contracts (Hangar `CONTRACTS` tab, `sundown_pilot_v1.contracts`), and this consolidated `## For Claude` section.
- **Phase 2 LSO Hotfix, Flight School & QA (Hoppy):** fixed the CVN-77 LSO wire grading (`curRwy.pos` → `curRwy.x`/`curRwy.z`), added Glacier Slalom + Caldera Skim to Assault Records (22 dossiers), added the 4-stage Ace Flight School (`#flightSchoolBtn`, medal #22 `top_gun_grad`), and ran a zero-error sweep of all 30 missions and 20 jets.
- **Phase 2 Carrier Approach & Records (Hoppy):** automatic ILS glideslope gates + CVN-77 Fresnel Meatball, Hangar `RECORDS` Assault Records dossier (20 entries, `sundown_pilot_v1.records`), and a mobile touch-button layout for portrait/landscape phones.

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

### Greg — Free Flight Sandbox, Canyon Speed-Trial Gates & Mach-1 Sonic Boom
- Added `#freeFlightBtn` (`FREE FLIGHT`) beside `#skyBtn` on the main menu: launches Free Flight Sandbox with 0 initial enemies, 99 missiles, all 4 playable airfields + `CVN-77` carrier + `KC-10 SKYHOOK` tanker, `K` key to spawn an instant 4-bandit dogfight (or Ace Boss every 3rd press), and 8 glowing Canyon Run Speed-Trial Gates (`CANYON_GATES`) through the East Alpine Canyon with persistent best time (`sundown_canyon_best`) and `+150 XP`.
- Added real Mach-1 Sonic Boom (`P.spd >= 340` m/s): Prandtl–Glauert vapor cone burst, sonic boom thump, camera jolt, and cyan `M1.XX` supersonic readout next to `SPD` on the HUD.

### Hoppy — Tactical Wingman Commands, HUD readout fix & Mission 16 Operation Sundown
- **Wingmen (`VIPER-2`, `VIPER-3`):** `makeWingmen()` spawns both in every playable sortie (including Free Flight; not in Mission 9 Ground Salvo). Mission 13 keeps them on standby (`wingStandby`) until `stealthAlert`, then they join. Orders `1`–`4` (`Digit1`–`Digit4` / numpad, or mobile `WING` cycle button at w-294, h-210): `1` COVER form-up + intercept threats near the player, `2` ATTACK the player's `lock` (radio `VIPER-2: Fox 2 on your mark!`), `3` SEAD dives on SAMs, flak (`aa`) and ground/destroyer targets, `4` HUNT nearest air threats. `updateWingmen(dt)` replaces the old Mission 7 ally loop. Fire rate/damage scale subtly with Pilot Level; wingman damage marks `wingHit`, and `killXp` pays `+40 XP` (`WINGMAN ASSIST`) once per target plus a killfeed line.
- **HUD fix:** top-left jet/SPW readout now uses `spwHudY(h)` = `max(64, h*0.085+24)`, so it sits below the letterbox bars (`h*.085`) during takeoff intro, kill-cam slow-mo and the nuke scene.
- **Mission 16 (`16  Operation Sundown`, `finale: true`):** carrier launch off `CVN-77` unless Runway Start is `OFF` (then airborne). `setupFinale()` / `updateFinale(dt)` run 3 phases: coastal SAMs + flak + 3 destroyers (`kind:'ship'`), then 8 cruise missiles + 4 escorts over the bay, then Twin-Ace bosses `SOL-1` & `SOL-2` (`ace:true`, faster turns, `updateAceFlares` pops flares at incoming missiles). Clear awards `+600 XP` (`OPERATION SUNDOWN`) and medal `sundown_ace` (14 medals). Generic win checks skip `M.finale`.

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

### Hoppy — Tactical Briefings, Difficulty Modes & Pilot Callsign

`sundown_pilot_v1` additions: `"diff": "pilot"`, `"skipBrief": false`, `"callsign": "MAVERICK"`. Difficulty tuning lives in `DIFFS` (damage, enemy cooldown, XP, turn, speed, rival flare multipliers). New medal `sundown_survivor` uses optional `xp:300` on its `MEDALS` entry. `GRADE_PAR` now covers all 24 missions.

### Greg — `A-10C Warthog` (7th Jet + GAU-8 `BRRRRT`), US Navy LSO Carrier Grading & Live NW Volcano
- Added **7th playable jet `A-10C Warthog`** (`jetMeshes.a10`, Lv 4, `2.05x` GAU-8 cannon + custom low-frequency `BRRRRT` audio, `1.55x` hull, `+4` missiles).
- Upgraded `CVN-77` carrier arrestor landings with authentic **US Navy LSO Grades** (`_OK_ 3-WIRE` `+300 XP` through `4-WIRE CUT` `+100 XP`).
- Added glowing molten lava lake & live eruption ash/magma plumes to the **NW Volcanic Caldera** (`[-10480, 9120]`).

### Hoppy — Adaptive Soundtrack & Mission 25 `Sundown Protocol`
- **`#musicBtn`** — menu button appended to the button row after `#skirmishBtn`. Text is `MUSIC: ON` / `MUSIC: OFF`, with `aria-pressed`. Toggles `sundown_pilot_v1.music` (default ON when missing). Independent of global `M` mute. Safe to restyle; keep the id and the text prefix `MUSIC:`.
- **Mission 25** — `MISSIONS[24]`, flag `protocol: true`, `carrierStart: true`, listed as `25  Sundown Protocol` under `ACT V · FINAL SORTIE`. Briefing entry is `BRIEFINGS[24]` (OVERLORD text, `th` threat markers, `rt` route). Par time `GRADE_PAR[24] = 420`.
- **Mission 25 HUD** — `drawProtocolHud()` draws one centered line at `h*.17`: `SUNDOWN PROTOCOL · PHASE n/3 ...`. Restyle freely.
- **New medal** — `campaign_hero` (Campaign Hero, `xp:400`), 17 medals total.
- **Audio** — `bgm` engine schedules into its own `bgmGain` (0.16) connected to `master`, so `M` mute still applies. Modes 0–3 chosen by `bgmWantedMode()`. Debug: `window.__bgmDebug()`.
- **TDZ hardening** — `AIRCRAFT`, `SPW_LIST`, `MEDALS`, `DIFFS` now sit directly above the `pilot` (`sundown_pilot_v1`) load. Keep any new startup tables above that load, and don't add startup calls that read `pilot` before it.

### Hoppy — TLS Tactical Laser, LASM Anti-Ship Missile & Cinematic Photo Mode
- **`SPW_LIST`** now has 6 entries: `4aam`, `eml`, `faeb`, `ecm`, `lasm` (Lv 6, ammo 6, cd 2.4) and `tls` (Lv 10, ammo 5, cd 2.2). The Hangar `SPECIAL WEAPON` tab renders them from the list, so no new markup. `spwUnlocked()` still honors `pilot.cheatAll`.
- **TLS** — state `tlsBeam` (`{t,max,a,b,hits}`, null when idle). `updateTls(dt)` runs from `updateSpw`. Beam is drawn on the HUD canvas in `drawSpwHud()` as three stacked strokes (wide crimson glow, red mid, white core) from `project(tlsBeam.a)` to `project(tlsBeam.b)`, plus a small `TLS LASER x.xs` label at `h*.2`. Sound: `sfxLaser()`.
- **LASM** — state `lasms[]` (phases `drop` → `skim` → `pop` → `dive`) and `lasmLock` (current LASM target for the HUD bracket). `updateLasm(dt)` runs from `updateSpw`; the missile body is drawn in `drawSpwWorld()` with `bombMesh`. Impact `lasmImpact()` calls `explode(p,3.4)`, whose built-in blast damage is subtracted so the center hit totals 480. HUD: amber corner bracket + `LASM LOCK x.x KM`, and a small `LASM` tag over each missile in flight.
- **Killfeed** — `pushKillFeed()` labels `lastHit==='tls'` as `TLS LASER` and `lastHit==='lasm'` as `LASM`. `noteKill()` grants `+160 XP (LASER KILL)` for `tls`.
- **Photo Mode** — globals `photoMode`, `photoHideHud`, `photoYaw`, `photoPitch`, `photoDist`; `setPhoto(on)` enters/exits and restores the saved mouse steering. `camera()` returns the orbit camera first when `photoMode && state==='play'`. The frame loop skips `update`, timers and `tickPilot` while `photoMode` (audio untouched). `hud()` returns right after clearing when `photoHideHud`, otherwise draws the bottom hint pill. `Esc` exits Photo Mode instead of pausing. Reset clears `photoMode`. Restyle the hint pill freely; keep `O`, `H`, `Esc` behavior.
- **Reset** also clears `tlsBeam`, `lasms`, `lasmLock`.

### Hoppy — Phase 2 Endgame Campaign (Missions 26–28), Ace Medals #18–#20 & Live 3D Hangar Showcase
- **Missions** — `MISSIONS[25..27]`: `26  Stratosphere` (`stratosphere:true`), `27  Iron Armada` (`ironArmada:true`, `ground:true`), `28  Ace of Aces` (`aceSquad:true`). `actFor()` returns `ACT VI · ENDGAME` for index >= 25. Briefings are `BRIEFINGS[25..27]`; the Mission 26 text contains `{CS}`, replaced with the callsign in `paintBriefing()`. Par times `GRADE_PAR[25..27] = 240, 330, 260`.
- **Endgame logic** — `setupEndgame()` is called at the end of `reset()`; `updateEndgame(dt)` runs after `updateProtocol`; `drawEndgameHud()` draws one centered status line at `h*.17`. State lives in `endgame` (`paid`, `escaped`, `tauntT`, `strato`...). ICBMs are enemies flagged `icbm:true` (drawn with the missile mesh, moved by `updateIcbm`). Squad aces are `rival:true, squad:true`. Win checks for these three missions are excluded from the generic air/ground win branches so each mission decides its own clear in `updateEndgame`.
- **Stratosphere sky** — post shader uniform `strato` (0..1), fed by `stratoAmount()`. Only Mission 26 raises it, based on altitude above 2,800 m.
- **Medals** — `star_interceptor`, `fleet_breaker`, `ace_of_aces` appended to `MEDALS` (20 total). No new markup.
- **Hangar showcase** — `#hangar` is the Hangar modal (there is no `#hangarModal`). `openHangar()` adds `.hangarShowcase` to `#hangar` and `.hangarShowcaseOpen` to `#menu` (fades the menu siblings, hides the briefing). The MutationObserver on `#hangar` removes the menu class on close. `camera()` returns `hangarCamera(dt)` while `hangarShowcaseOn()`; it eases from the current camera into a slow orbit, offsets the look target so the jet sits right of the card on wide screens, and guards against non-finite values. When the showcase ends, `camEye` is reset so the gameplay chase camera doesn't jump. The player jet is always drawn during the showcase. `#hangarLiveryBtn` in the AIRCRAFT tab forwards to `#liveryBtn`. Showcase CSS is at the top of the `<style>` block (`#menu #hangar.hangarShowcase...`). Restyle freely; keep the class names.

### Hoppy — Phase 2 Night-Ops (FLIR/NVG), Missions 29–30 Campaign Finale, Completion Tracker & Save Codes
- **Optics key is `8` (`Digit8`).** `N` = Nuke, `V` = look-back, `G` = bomb, and `I` = Greg's Airshow Smoke Pods, so no letter key is free. `OPTICS_KEY='Digit8'`; the handler ignores it if a user rebinds something to `Digit8` (`opticsKeyFree()`). Mobile touch button `OPTIC`. CONTROLS lists `8`.
- **Optics** — `opticsMode` 0/1/2 = NORMAL / NVG GREEN / FLIR WHITE-HOT. `cycleOptics()` toggles classes `opticsNvg`/`opticsFlir` on `#gl` (CSS filters) and `#opticsFx` (scanlines/vignette overlay inserted before `#hud`). `drawOpticsHud()` draws the thermal markers and the top-right pill, and resets to NORMAL on menu/menu_end. Declared with `var` because the startup `reset()` runs before this block.
- **Missions** — `MISSIONS[28]` `29  Night Watch` (`nightWatch:true`), `MISSIONS[29]` `30  Sundown Zero` (`sundownZero:true`, `ground:true`). `actFor()` returns `ACT VII · NIGHT OPS FINALE` for index >= 28. `BRIEFINGS[28..29]`, `GRADE_PAR[28..29] = 280, 300`. `setupNightOps()` runs after `setupEndgame()` in `reset()`; `updateNightOps(dt)` after `updateEndgame`; `drawNightOpsWorld()` / `drawNightOpsHud()`. Both missions are excluded from the generic air/ground win checks and from `rivalAllowed()`. State: `nightOps` (convoy, base, wave) and `zeroOps` (phase, vent, damPos). `ZERO_CEILING=380`. New meshes: `damMesh`, `convoyTruckMesh`.
- **Medal** — #21 `sundown_zero` appended to `MEDALS` (21 total).
- **Hangar** — `completionHtml()` is inserted under the career header (`#campaignCompletion`). `#exportSaveBtn` / `#importSaveBtn` sit in the footer next to CLOSE and are wired by `bindCareerTools()` at the end of `renderHangar()`. `exportSaveCode()` / `importSaveCode()` / `applySaveCode()` handle `SDS1-` base64 codes with the same sanitizing as the pilot load.
- **Phase 2 Night-Ops & 30-Mission Finale (Hoppy):** FLIR/NVG optics on `8`, Missions 29 Night Watch & 30 Sundown Zero, medal #21 Sundown Zero, Hangar completion tracker and SDS1 save export/import.

## For Claude
Single consolidated design brief (the earlier duplicate `## For Claude` blocks were merged here; feature notes from those passes are kept above as plain `###` sections). Gameplay markup uses minimal inline glass styles on purpose. Restyle freely with CSS, but **do not rename ids/classes** because JS looks them up. Push design work to `claude/cinematic`. Line numbers are for `index.html` at this commit.

### Screens & modals
| Element | Where (line) | Polish goal |
|---|---|---|
| `#menu`, `#title`, `#sub`, `#keys` | 43–46 | Title screen / Mission Complete share `#menu`. Keep the glass look. |
| `#missions` + `.gradeBadge.gradeS\|gradeA\|gradeB\|gradeC` | 47, built by `paintMissions()` | Mission buttons with best-grade badges. The hidden custom-skirmish slot is never listed. |
| Menu button row: `#go`, `#nextMissionBtn`, `#bindsBtn`, `#upgBtn`, `#rwyStartBtn`, `#skyBtn`, `#liveryBtn`, `#freeFlightBtn`, `#skirmishBtn`, `#customSkirmishBtn`, `#diffBtn`, `#skipBriefBtn`, `#musicBtn` | 48; `#customSkirmishBtn` inserted after `#skirmishBtn` at 4436, `#musicBtn` at 3988, `#diffBtn`/`#skipBriefBtn` near 3839 | Consistent secondary pill buttons. `#customSkirmishBtn` (`CUSTOM SKIRMISH`) should match `#skirmishBtn` / `#freeFlightBtn`. Optional unspent-points badge on `#upgBtn`. |
| `#pilotLine` | 49, written by `paintPilot()` | Turn the dim text line into a pilot card (level, rank, XP, points). |
| `#sortieDebrief.sortieDebrief`, `#debriefGrade`, `#debriefGrid`, `.debriefCell`, `.debriefNote`, `#debriefDiff` | 50, `showDebrief()` 1800 | Compact glass debrief; grade colors S gold, A green, B blue, C dim. |
| `#hangar` (Hangar modal; there is no `#hangarModal`) | 51, `openHangar()` 1745 | Backdrop blur. `.hangarShowcase` / `.hangarShowcaseOpen` drive the live 3D showcase (CSS lines 21–25). |
| `#bindPanel`, `#cheatPanel` | 52–53 | Keybind and CHAOS panels. |
| `#briefingModal` > `#briefingCard` | created 3852, `openBriefing()` 3936 | Glass card matching `#hangarCard`. Children: `#briefAct`, `#briefTitle`, `#briefMap`, `#briefText`, `#briefLoadout`, `#briefLaunch`, `#briefHangar`, `#briefDiff`, `#briefBack`. |
| `#skirmishModal` > `#skirmishCard` (new) | created 4432, `paintSkirmishModal()` 4423 | **New.** Custom Skirmish Builder. Rows `.skirmishRow[data-cs=arena\|force\|count\|weather\|boss]`, option buttons `.csOpt[data-cs-key][data-cs-val]` (selected ones get class `selected` plus inline gold border/text), footer `#skirmishLaunch` (gradient, same as `#briefLaunch`) and `#skirmishBack`. Style rows as segmented controls; keep the selected state visible. Backdrop click / `Esc` closes. |
| `#contractToast` (new) | created on demand 4323 | **New.** `CONTRACT COMPLETE: … +N XP` toast, fixed top-center at 22% height. Give it a glass pill + slide/glow in. |
| `#saveToast`, `#saveCodeBox` | 4256, 4262 | Save export/import toast and fallback code box. |
| `#opticsFx` (`.nvg` / `.flir`) + `#gl.opticsNvg` / `#gl.opticsFlir` | 4058 | NVG/FLIR overlays and filters. |

### Hangar (`renderHangar()` line 1696)
| Element | Polish goal |
|---|---|
| `#hangarCard`, `#callsignRow`, `#callsignInput`, `#pilotCardCall` (3964) | Glass card, callsign row under the heading. |
| `#campaignCompletion` (4253) | Completion tracker bar under the career header. |
| `#hangarTabs` (1702) + `.hangarTab[data-tab=upgrades\|aircraft\|spw\|medals\|contracts]` | **`CONTRACTS` tab is new.** Active tab has class `active`. |
| `#hangarUpgrades`, `.upgRow`, `.ico`, `.pips`, `[data-buy]` | Upgrade rows with 5-pip meters. |
| `#hangarAircraft`, `.acRow`, `#hangarLiveryRow`, `#hangarLiveryBtn` | Jet list + livery button. |
| `#hangarSpw`, `.spwRow` | Special weapons (6). |
| `#hangarMedals`, `.medalRow`, `#careerLog` | 22 medals (incl. #22 Top Gun Graduate) + career log. |
| `#hangarContracts`, `.contractRow[data-contract]`, `.contractProg`, `.contractBar` (new, `contractsHtml()` 4333) | **New.** 3 active Ace Contracts with `p/goal` progress and `+XP`. Style like medal rows with slim progress bars; animate bar fill on progress. |
| Footer `#upgClose`, `#exportSaveBtn`, `#importSaveBtn`, `#upgReset` | Footer buttons. |

### Canvas HUD (drawn each frame; restyle colors/fonts in code)
- `drawPilotHud()` (1689): XP bar, `LV n RANK`, difficulty + callsign line, `xpPops`, `lvlBanner`.
- `drawSpwHud()` (1959): jet/SPW readout (y from `spwHudY(h)`, keep below `h*.085`), 4AAM brackets, ECM ring, TLS/LASM visuals, `medalBanner`.
- `drawWingHud()` (2047): squad order bar and wingman diamonds. `drawFinaleHud`, `drawProtocolHud`, `drawEndgameHud`, `drawNightOpsHud`, rival brackets, optics pill: centered status lines.
- Mobile touch buttons (`SPW`, `WING`, `OPTIC`, `VTOL`): keep positions clear.

### New gameplay systems (for reference)
- **Custom Skirmish:** `customSkirmishCfg` (saved to `localStorage.sundown_custom_skirmish`). Launching appends a temporary mission (`custom:true`) at `customSlot` = end of `MISSIONS`; `dropCustomSlot()` removes it and restores the previous mission/sky when the player picks a campaign mission, Free Flight or instant Skirmish. `setupCustomSkirmish()` (4394) runs at the end of `reset()`; `updateCustomSkirmish()` (4418) decides the win. Generic win checks and the Sky Leviathan kill skip `M.custom`. Grades, `pilot.missions` and mission advance are not touched by custom sorties. Weather map: Golden Hour→SUNDOWN, Overcast→TWILIGHT, Night Ops→NIGHT OPS, Storm→STORM SQUALL.
- **Ace Contracts:** `CONTRACT_POOL` (4294, 14 contracts), `ensureContracts()`, `contractProgress(id,n)`, `contractsHtml()`. Saved as `sundown_pilot_v1.contracts = {active:[{id,p}×3], done}`. Hooks wrap `killXp`, `noteSunSpoof`, `noteLanding`, `finishSortie`, `applySaveCode`; stunt hooks sit inline next to the BRIDGE/ARCH/WIND SLALOM XP awards.


### Phase 2 Carrier Precision Approach, ASSAULT RECORDS & Mobile HUD (Hoppy)
| Element | Where | Polish goal |
|---|---|---|
| ILS glideslope gates + Meatball | `updateIlsGuide()` 4566, `drawIlsGuide()` 4597, state `ilsGuide`; drawn from a wrapper around `hud()` | Canvas HUD. Keep the Meatball readable: datum lights, ball colors (amber on slope, yellow high, red low), `HIGH / ON GLIDESLOPE · CALL THE BALL / LOW`, centerline cue. Smaller Meatball on mobile (118×132 at x=10). |
| `#recordToast` | created on demand by `recordToast()` 4680 | `RECORD UNLOCKED: … +100 XP` toast, fixed top-center at 28% height, green border. Match `#contractToast`. |
| Hangar `RECORDS` tab | `.hangarTab[data-tab=records]`, `#hangarRecords`, `#recordsCount`, `.recordCat[data-cat=ace\|boss\|stunt]`, `.recordRow.locked\|.unlocked[data-record]`, `.recordSil` (`recordsHtml()` 4691) | 22 dossier rows in 3 categories with a `RECORDS X/22` counter. Locked rows are dimmed silhouettes with the classified label and a hint; unlocked ace rows show `Times defeated: N`. The tab button is appended by a `renderHangar()` wrapper, like `CONTRACTS`. |
| Mobile touch layout | `touchLayout()` 4743, `touchLayoutActive()`; used by `touchBtn()` 2501 and the touch draw block 3908 | Buttons are canvas circles. Portrait: 4×3 grid, r=24. Landscape: 6×2 grid, r=21. Keep them clear of the bottom panels, Target Intel card, radio bar, caution strip and Meatball. |

- **Records data:** `ASSAULT_RECORDS` 4653 (22 entries; Glacier Slalom `stunt_glacier` and Caldera Skim `stunt_caldera` unlock from the `GLACIER SLALOM!` / `CALDERA SKIM!` messages). `pilot.records = {recordId: count}`; `cleanRecords()` sanitizes it on load and after `applySaveCode()`. `unlockRecord(id, countIt)` awards +100 XP only on the first unlock. Unlock hooks: a `killXp` wrapper (ace `call`/`aceName`, `levCore`, `icbm`, `balloon`, `bunkerVent`), a `say()` wrapper (stunt messages BRIDGE RUN / TUNNEL RUN / ARCH RUN / WIND SLALOM / LAUNCH ESCORT / EYE OF THE STORM / BAY RING RALLY COMPLETE / STRATOSPHERE INTERCEPT / GLACIER SLALOM / CALDERA SKIM, plus TYPHOON-CLASS SSBN SUNK), and a `tickPilot` wrapper (sunk SSBN object, destroyed bunker vent).
- **CVN-77 LSO hotfix:** wire grading now uses `curRwy.z` / `curRwy.x` (3238, 3240). The old `curRwy.pos` read threw on every carrier trap.

### Phase 2 LSO Hotfix, Ace Flight School & QA Sweep (Hoppy)
| Element | Where | Polish goal |
|---|---|---|
| `#flightSchoolBtn` (`FLIGHT SCHOOL`) | inserted right after `#customSkirmishBtn` (4988) | Match the other secondary menu pills. |
| `#fsBanner` > `#fsBannerStage`, `#fsBannerHint` | created on demand by `fsBanner()` (4900) | Top-center stage banner at 9% height, minimal inline glass. Show the stage title and the control hint; it hides on graduation or exit. |
| `#fsGradBanner` | created on demand by `fsGradBanner()` (4905) | Gold graduation banner at 18% height on the menu after graduating; auto-hides after 6.5 s. |

- **Flight School flow:** `launchFlightSchool()` (4983) appends a temporary `flightSchool:true` mission at `fsSlot`, snapshots `pilot.grades` / `pilot.missions`, and starts it with the briefing skipped. `fsSetup()` (4920) places the player and the 3 target drones. `updateFlightSchool(dt)` (4946) runs from a `tickPilot` wrapper and advances stages 1→4. Graduation calls `grantXp(500)` and `awardMedal('top_gun_grad')`, then `finishFlightSchool(true)` (4970) returns to the menu and restores the snapshot. A death or other end calls `finishFlightSchool(false)`. Target drones use the `trainDrone` branch in the enemy loop (3303): slow, unarmed. Stage-3 practice missiles carry `practice:true` and deal no damage. Win checks (3379, 3391, 3394) and `rivalAllowed()` skip `M.flightSchool`.

### Phase 2 Post-Sortie Flight-Path Replay, Endless Wave Survival & Dish Buzz Record (Hoppy)
| Element | Where | Polish goal |
|---|---|---|
| `#debriefMap` (canvas 280×150) | appended inside `#sortieDebrief` by `mountDebriefMap()` | Tactical 2D replay: dark radar panel, faint grid, coastline tint, landmark squares, glowing cyan-gold flight line drawn over ~3 s, markers kill `✕` (red), boss `★` (gold), trap `⚓` (cyan), stunt `◆` (green). Keep it readable and compact on mobile; the debrief wraps (`flex-wrap`). |
| `#survivalBtn` (`SURVIVAL`) | inserted right after `#flightSchoolBtn` | Match the other secondary menu pills. |
| `#survivalBadge` | created on demand by `svBadge()`, fixed top-center at 52 px | Compact glass badge `SURVIVAL · WAVE X · BEST Y`; hidden in Photo Mode when the HUD is hidden and outside Survival. |
| `#survivalBoard` > `.survivalRow` | inside `#sortieDebrief` on Survival Run Ended | Top-5 leaderboard list; the current run's row is gold (`data-current="1"`). |
| `#survivalAgainBtn` (`PLAY AGAIN`) | inside `#sortieDebrief` on Survival Run Ended | Match the primary menu buttons. |
| `#bestSurvivalWave` | appended to `#careerLog` in the Hangar Medals tab when best > 0 | Inline text `· Best Survival Wave: N`. |

- **Replay data:** `sortie.track` / `sortie.events` are reset in `reset()`. `tickReplay()` samples every 0.8 s from a `tickPilot` wrapper. Events come from `killXp` and `say()` wrappers. `finishSortie()` snapshots them into `debriefTrack` / `debriefEvents`, and the `showDebrief()` wrapper mounts the canvas. `stopDebriefReplay()` cancels the animation.
- **Survival flow:** `launchSurvival()` drops any Custom Skirmish / Flight School slot, appends the `survival:true` slot, snapshots grades and missions cleared, and launches with the briefing skipped. `svSpawnWave(w)` builds each wave. `updateSurvival(dt)` advances the wave 1.2 s after `svWaveLeft()` reaches 0. `endSurvivalRun()` saves the Top-5 list to `pilot.survival`, restores the campaign snapshot, returns to the menu and calls `showSurvivalDebrief()`. Win checks, the Leviathan-death win, and `rivalAllowed()` skip `M.survival`. The Typhoon SSBN update runs in Survival only for a Survival boss-wave sub (`typhoonSub.svWave`). Medal #23 `endless_ace` is pushed onto `MEDALS`.
- **Records:** `ASSAULT_RECORDS` now has 23 entries. `stunt_dish` unlocks from the `DISH BUZZ!` message through a `say()` hook.

### Phase 2 Time-Attack Circuits, Patch Notes Reader & Stadium Flyover Record (Hoppy)
| Element | Where | Polish goal |
|---|---|---|
| `#trialBtn` (`TIME TRIAL`) | inserted right after `#survivalBtn` | Match the other secondary menu pills. |
| `#trialModal` > `#trialCard` | created on demand at startup, `paintTrialModal()` | Glass card matching `#skirmishCard`. Rows `.trialRow[data-trial=canyon\|bay\|volcano]`, each with the circuit name, description, Gold/Silver/Bronze pars, `.trialBest`, and a `.trialStart[data-trial-idx]` `START` button. `#trialBack` closes it, and so does clicking the backdrop. |
| `#trialBadge` | created on demand by `ttBadge()`, fixed top-center at 52 px | Compact glass pill `TIME TRIAL · GATE X/10 · M:SS.T · GOLD PACE ±N.Ns`; hidden in Photo Mode when the HUD is hidden and outside trials. Shares its spot with `#survivalBadge`, but the two modes never run together. |
| `#trialAgainBtn` (`RUN AGAIN`) | inside `#sortieDebrief` after a trial | Match the primary menu buttons. |
| `#trialCareer` | appended to `#careerLog` in the Hangar Medals tab once any circuit is finished | Inline text `· Time Trial Gold: N/3`. |
| `#notesBtn` (`PATCH NOTES`) | appended to the title button row | Match the other secondary menu pills. |
| `#notesModal` > `#notesCard` | created on demand at startup | Glass card. Children: `#notesClose`, `#notesSource` (live vs built-in summary), `#notesBody` (scrollable rendered notes; headings are `.notesH.notesH1`–`.notesH4`, plus `ul/li`, `code`, `b`, `i`). |

- **Time trial flow:** `TRIALS` holds the 3 circuits (`gates` are `[x, y, z]`; `ttGatePos()` raises any gate below `terrainHeight + 55`). `launchTrial(i)` drops other temporary slots, appends the `timeTrial:true` slot, snapshots grades and missions cleared, and launches with the briefing skipped. `ttSetup()` (from the `reset()` wrapper) places the jet at the circuit start, facing Gate 1, and clears enemies. `updateTrial(dt)` runs the timer and checks gate passes with a segment-to-gate distance under `TRIAL_RADIUS` (125 m). `drawTrialGates()` draws the rings and chevron from a `hud()` wrapper. `finishTrial(finished)` saves `pilot.trials[id] = {best, tier}` when the time improves, pays the tier XP, checks Medal #24 `mach_legend`, restores the campaign snapshot, returns to the menu and calls `showTrialDebrief()`. A death or exit before Gate 10 ends the run as DNF. Win checks and `rivalAllowed()` skip `M.timeTrial`. `cleanTrials()` sanitizes `pilot.trials` on load and after Save Code import.
- **Patch notes reader:** `loadPatchNotes()` fetches `./PATCH_NOTES.md` (skipped on `file://`) and falls back to `NOTES_FALLBACK`. `notesToHtml()` escapes everything with `notesEsc()` before adding formatting tags.
- **Records:** `ASSAULT_RECORDS` now has 24 entries. `stunt_stadium` unlocks from the `STADIUM FLYOVER!` message through a `say()` hook.

### Phase 2 Boss Rush (ACE GAUNTLET), Medal #25 & Newest Stunt Records (Hoppy)
Current `index.html` element index (line numbers at this commit, after rebasing onto `3b59b56`):

| Element | Where (line) | Polish goal |
|---|---|---|
| `#menu`, `#title`, `#sub`, `#keys` / `#missions` / `#pilotLine` / `#sortieDebrief` / `#hangar` (Hangar modal; there is no `#hangarModal`) | 43–46 / 47 / 49 / 50 / 51 | Title, mission list, pilot line, debrief, Hangar. |
| `#briefingModal` > `#briefingCard` | created 4434, `openBriefing()` 4518 | Glass briefing card. |
| `#skirmishModal` > `#skirmishCard` | created 5014, `paintSkirmishModal()` 5005 | Custom Skirmish Builder. |
| `#trialModal` > `#trialCard` | created 5768 | Time Trial circuit picker. |
| `#gauntletModal` > `#gauntletCard` | created 6003 | **New.** Boss Rush picker: 5 `.gauntletRow[data-stage]` rows (cleared stages show a green `✓`), `#gauntletBests` (`BEST STAGE: N/5 · BEST CLEAR TIME: M:SS.S · FULL CLEARS: N`), `#gauntletLaunchBtn` (`LAUNCH GAUNTLET`, red-gold gradient) and `#gauntletBack`. BACK, `Esc` or a backdrop click closes it. |
| `#notesModal` > `#notesCard` | created 5829 | Patch notes reader. |
| `#debriefMap` (canvas 280×150) | created 5457 by `mountDebriefMap()` inside `#sortieDebrief` | Flight-path replay, also shown on Boss Rush results. |
| `#survivalBadge` / `#trialBadge` | created on demand 5545 / 5685 | Top-center mode pills at 52 px. |
| `#gauntletHud` | created on demand 5936 by `brHud()` | **New.** Top-center pill at 52 px: `BOSS RUSH · STAGE X/5 · M:SS.S · BOSSES LEFT: N`. Salmon text on dark glass with a red border. Hidden in Photo Mode when the HUD is hidden. |
| `#survivalBtn` / `#trialBtn` / `#gauntletBtn` (`BOSS RUSH`) / `#notesBtn` | 5594 / 5773 / 6009 / 5838 | Title button row order: … `SURVIVAL`, `TIME TRIAL`, `BOSS RUSH`, … `PATCH NOTES`. |
| `#gauntletAgainBtn` (`RUN AGAIN`) | inside `#sortieDebrief` after a Boss Rush run, 5955 | Match the primary menu buttons. |
| `#gauntletCareer` | appended to `#careerLog`, 6033 | Inline text `· Boss Rush Best: N/5 · M:SS.S`. |
| Hangar `RECORDS` tab: `#hangarRecords`, `#recordsCount` | 5171, `recordsHtml()` 5170 | 28 dossier rows, counter `RECORDS X/28`. |

- **Boss Rush flow:** `BR_STAGES` lists the 5 stages. `launchBossRush()` (5982) drops other temporary slots, appends the `bossRush:true` slot, snapshots grades and missions cleared, and launches with the briefing skipped. `brSetup()` (from the `reset()` wrapper) places the jet over the bay. `brSpawnStage(s)` (5882) builds each stage from existing boss pieces (Rival Aces, Iron Armada ships + Typhoon SSBN, Sky Leviathan, ICBMs, the 6-ace squadron). `updateBossRush(dt)` (5929) runs the timer, and 1.2 s after `brLeft()` reaches 0 it calls `brClearStage()`. That pays +200 XP, then waits 2.6 s before `brNextStage()` applies the rearm and 50% hull repair. `finishBossRush(won)` (5959) saves `pilot.gauntlet`, pays the +1,200 XP bonus and awards Medal #25 `gauntlet_king` on a 5/5 clear, restores the campaign snapshot, returns to the menu and calls `showBossRushDebrief()`. Win checks, the Leviathan kill handler, the Typhoon surfacing update and `rivalAllowed()` all account for `M.bossRush`. `cleanGauntlet()` sanitizes `pilot.gauntlet` on load and after Save Code import. Campaign Mission 23 `Ace Gauntlet` (`M.gauntlet`) is unchanged and separate.
- **Records:** `ASSAULT_RECORDS` (5129, plus later pushes) now has 28 entries. `stunt_lighthouse`, `stunt_spiral`, `stunt_wheel` and `stunt_deck` unlock from the `LIGHTHOUSE CLIMB!`, `ORBITAL SPIRAL!`, `WHEEL BUZZ!` and `DECK SKIMMER!` messages through a `say()` hook (6035+).
- **Counts at this commit:** 33 jets, 25 Ace Medals, 28 Assault Records, 30 campaign missions.
