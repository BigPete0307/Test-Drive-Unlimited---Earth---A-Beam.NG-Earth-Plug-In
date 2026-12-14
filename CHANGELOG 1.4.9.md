# TDU Earth 1.4.9 Changelog

### Road-Locked Race Checkpoints (Zero Off-Road Gates on Road Races)
- **OSRM Road-Polyline Checkpoint Locking:** Quick-Start time trials and road races now automatically snap every unsnapped checkpoint onto BeamNG.Earth's live OSRM drivable road polyline in monotonic route order (`hydrateQuickRouteFromEarthGps`), keeping gates and finish arches directly on the highway that the blue GPS arrows follow.
- **Strict Local Navgraph Road-Edge Invariant (`world_routes.resolve`):** Every non-offroad race checkpoint is marked `onRoadRequired` and locks strictly onto the nearest allowed drivable road edge (scanning loaded `map.nodes` edges if needed and permanently updating its geodetic anchor). Road-race checkpoints will never materialize off-road on hillside or jungle terrain; off-road races remain completely unrestricted.

### High-HP Drivetrain & Clutch Upgrade Fix (Street T4/T5 & Grand Tour T4/T5)
- **Scaled Clutches, DCTs, Torque Converters & AWD Couplings (`cargoHardware.lua`):** Boosted Workshop builds now automatically upgrade `frictionClutch` and `centrifugalClutch` `lockTorque` + thermal resistance, `dctGearbox` `lockTorque`, `torqueConverter` `converterTorque` / `lockupClutchTorque` / `kFactorCoef`, and `viscousClutch` / `splitShaft` AWD transfer capacity proportionally with engine torque, recalculating `maxClutchAngle` / `maxLockupClutchAngle` via `powertrain.calculateTreeInertia()`. High-HP AWD builds (such as BMW E34 on Street T4/T5) now hook cleanly and accelerate straight through every gear instead of slipping the clutch and banging the rev limiter.
- **Rev-Limiter-Safe Shift Points:** Capped automatic/DCT/arcade `highShiftUpAV` safely below `min(maxAV, revLimiterAV)` so modded engines with lower rev limiters always upshift cleanly before hitting the limiter.

### Workshop Stance, Handling, Aero, Weight & Race-Shift Upgrades
- **Wider Rims & Truly Wider Tires Auto-Fit (`parts.lua`):** Street T2+, Grand Tour T3+, and Overland T2+ builds now auto-upgrade compatible wider rims (matching lug pattern, tasteful diameter) and fit matching wide sport/semi-slick/slick or tall mud-terrain tires onto the new rims.
- **Performance Alignment, Wider Stance & Optimal Tire Pressure (`parts.lua`):** Dials motorsport negative camber (`$camber`), positive caster (`$caster`), wider track offsets (`$trackoffset`), and branch-matched tire pressures (`28–30 PSI` Street, `34–35 PSI` Grand Tour, aired-down `19–26 PSI` Overland) where supported, restoring stock values cleanly on revert.
- **2000 Hz Speed-Sensitive Aero Downforce (`cargoHardware.lua`):** Applies real `v²`-scaled front/rear downforce (`44/56` balance, safety-capped at 42% curb weight) across sprung chassis nodes on Street and Grand Tour builds so high-HP cars stay planted at 150–220+ mph.
- **Safe Body Weight Reduction (`cargoHardware.lua`):** Trims up to `-14%` sprung chassis/interior mass on Street T5 (`-8%` Grand Tour T5) without touching wheels, suspension, drivetrain, or light trim nodes.
- **Higher Tire Grip Ceiling & Faster Race Shifts:** Raised high-tier tread grip up to `+32%` on Street T5 (`+24%` Overland, `+22%` Grand Tour) and trimmed sluggish factory shift delays by up to `-60%` across automatic, DCT, manual, and sequential shift logic (leaving ESC untouched).

### Imperial Units Across the UI
- Converted remaining hardcoded metric (`km` / `km/h`) displays across Workshop Build Studio (`On this line` / `On-line driving` mileage), Stage 1–5 unlock descriptions, time trial & AI ladder cards, bash bar tooltips, missed-gate HUD alerts, and race/freight distance notices to imperial (`mi` / `ft` / `mph`), defaulting UI units to imperial.

### Traffic and palms
- Restore standard traffic now sends regional cars directly to BeamNG. If the vehicle scan fails, traffic can resume with a mix of base-game cars.
- Slender palms now bend or fall under impact, including tall fan palms. Giant redwoods stay rooted.

### Workshop upgrades and tree collisions
- Street, Overland and Grand Tour check the previous build before offering or charging for an upgrade. A higher tier keeps your engine and tunes it when another trim would be weaker.
- On the next catalog refresh, previously purchased builds with confirmed performance losses receive a free tune while retaining their installed vehicle configuration.
- Improved Overland tire grip and preserved compatible wheels when moving up a tier. Fixed Hunter and Breaker bars losing effects at higher tiers.
- Slender forest beeches, aspens and other narrow trunks now break more easily. Large redwoods stay rooted.

### Utility builds
- Choose Workshop > Upgrade map > Utility. Carrier, Hauler, Recovery, Heavy Rig and Titan give you five Class U builds for heavy loads and pushing. The tradeoff for pulling power is lower top speed.
- Fitting Utility pauses the road tune and its perk. Restore the road build for free. Existing Light and Heavy purchases count toward T1 and T2, and existing kits remain fitted until you switch.
- T2 requires 8 different light deliveries and 25 delivery miles in the same vehicle. Use T2 or higher for 3 different freight loads to unlock T3, 8 and 40 miles for T4, then 15 and 100 miles for T5.
- Freight pays an extra 4% per Utility tier. Prices and payloads depend on your vehicle. Park for a measured payload before choosing a job. Fit a bash bar separately for contact protection.

### Adaptive Utility handling
- Carrier softens the suspension when empty and adds support as freight loads. Hauler adds cornering and braking support.
- Recovery adjusts limited-slip axle locking for tight yard turns and low-speed pushes. Heavy Rig softens damping and anti-roll response over bumps. Titan holds extra support through loaded lane changes.
- Engine cooling now improves at every Utility tier. The Workshop shows live suspension and axle settings where the vehicle supports them. The Slim HUD shows the current handling mode and payload.

### Quicker Earth launches and suspension protection
- Weight reduction preserves structural and suspension mounting points to prevent front cradle failures at rest.
- Load the active career car directly when its saved configuration is available. Keep normal spawn verification and the existing fallback for unavailable cars.
- Quick start traffic uses lighter regional vehicles on startup. Choose Full-detail traffic in Settings to start with your installed vehicles instead.

### Quick Start traffic fix, smarter off-road routes, smooth GPS arrows & fast car spawning
- Fixed Quick Start lightweight traffic staying parked on BeamNG.Earth when modded cars trigger BeamNG's `core/vehicles.lua` aggregate filter error during `simple_traffic` activation, with an automatic parked-car cleanup and fallback guard.
- Rebuilt off-road course generation to launch aligned with your vehicle heading, stay committed to coherent sweeping lines instead of zigzagging across roads, follow nearby unpaved dirt/gravel trails when present, use 2-step terrain lookahead, and spline-smooth the final ribbon.
- Smoothed blue GPS ground arrows and 3D floating chevrons with quadratic Bezier lead-in curves and 24 m chord tangents so guidance flows naturally without jumping or twisting.
- Eliminated double full vehicle respawns when switching garage cars by merging saved parts, look fills, and cached Workshop tune variables directly into the initial spawn configuration.
- Optimized AI race staging with cached rival catalog pools, fast-spawn weighting for warm/stock models, staggered multi-frame rival spawning, deferred paint/tune sync, and cached configuration audits to stop race-start hangs.

### Trailblazer off-road stage designer & pace-note guidance
- Added terrain-driven off-road stage design (`offroad_survey.lua`, `offroad_designer.lua`, `offroad_guide.lua`) that surveys loaded terrain, water, buildings, roads, trails, and trees before plotting a sweeping, fixed off-road stage with named checkpoints on natural landmarks (summits, crossings, corner exits, jump landings).
- Unified off-road guidance into one voice: disables conflicting road GPS during designed stages, aligns ground arrows and corner chevron boards to the stage line, and adds rally pace notes (corner severity, crests, jumps, road crossings, and off-line recovery).
- Planned per-point stage speeds are now shared with off-road duel and AI race rivals for realistic cornering pace.

### Hotfix 1.4.9.1
- **Direct Launch Fix (`Start-TDU-Earth.ps1`):** Fixed `-level levels/beamng_earth/main.level.json` so `START TDU EARTH.cmd` once again launches straight into BeamNG.Earth without stopping at the main menu.
- **Destruction Physics & Audio Polish:**
  - Mature tall palms (`> 12.5 m`) now use heavy trunk physics instead of medium, so big palms feel appropriately sturdy while young/mid palms still snap cleanly.
  - Rebalanced breakaway utility/light poles (lower center of mass, lighter top shaft, cleaner breakaway root shear, and realistic gravity topple pace) so electricity poles and streetlights tip away naturally instead of slamming straight down onto your roof.
  - Added 3D metallic impact/shear audio on fire hydrant hits and a live 3D rushing-water sound (`SFXEmitter`) on bursting hydrant geysers.
- **Direct Buy During Test Drive:** Added a **Buy car ($price)** button right inside the active Test Drive banner so you can purchase the car you are previewing immediately without hunting for it again in the dealership.
- **Class Licence Minimap Checkpoints & Anti-Jump Fix:** Enabled BeamNG.Earth minimap checkpoint routes and finish arches for all class licence exams (including A7) so checkpoints stay visible on the minimap even with 3D road arrows disabled, and tightened sequential route-index weighting so circular/looping courses stop jumping between checkpoints.
