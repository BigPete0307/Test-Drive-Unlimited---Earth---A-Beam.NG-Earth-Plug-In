# TDU Earth 1.4.8 Changelog

### Time Trial & Race Checkpoint Navigation Overhaul
- **1:1 Locked BeamNG.Earth GPS Routing:** Earth's GPS route now always starts at your exact active checkpoint (`currentCp`) and queues consecutive upcoming gates in order (up to Earth's 11-waypoint limit) ending at the finish — preventing off-route reroutes from bypassing intermediate checkpoints.
- **Self-Healing GPS Watchdog & Auto-Catch-Up:** Continuously checks that Earth's active GPS target matches your current TDU gate. If Earth's 40 m waypoint check pops a gate right as you flash past on a divided highway, TDU auto-credits it instead of stalling; if you genuinely miss a turn or clear GPS, Earth's blue arrows automatically reroute back to your active checkpoint.
- **Earth-Matched Gate Capture & Rebase-Safe Anchors:** Widened world-routed highway/time-trial gates to **42 m** (**45 m** in tunnels), off-road gates to **22 m**, and local race gates to **24 m**, with high-speed segment sweep and geographic fallback so fast driving or queued road tiles never eat a gate. Tightened road-snap from **55 m** down to **18 m** (with 38 m grade tolerance) so gates stop jumping onto the opposite carriageway, and preserved immutable geodetic anchors across floating-origin rebases.
- **Quick-Start Road Polyline Hydration:** Quick-Start time trials now hydrate real road polylines from BeamNG.Earth's live `gpsRoute()` for fallback ground arrows, turn chevrons, and HUD route outlines.
- **Live HUD Distance, Missed-Gate Alerts & Long-Range Beacons:** Added live distance to the current gate in the HUD (`Gate 2/4 · 1.4 km · 14:22`), immediate off-route warnings if you drive away from a missed gate, rebase-proof geodetic compass bearings, 450 m checkpoint columns with 3 km sky-beacons (pulsing amber if missed), and a checkpoint chime on each cleared gate.

### Breakable Environment Physics & Performance Hotfix
- **Realistic 9.0 m / 90 kg Breakaway Streetlamps & Lanterns (`pole.pc`):** Added a dedicated breakaway light-pole JBeam tier with realistic top-weighted moment of inertia, `1000 N` slip-base shear, and aerodynamic whip-damping (`dragCoef: 90`) for streetlights, lanterns, pedestrian lamps, traffic signals, and rail crossings — stopping poles from snapping backward like a mousetrap or pancaking compact car roofs. Heavy wood/concrete utility poles remain on the heavier `medium` tier.
- **Zero-Lag Fire Hydrant & Prop Impacts:** Pre-warmed all prop debris pools (`water_geyser`, `water_spray`, `glass_shard`, `metal_debris`, `wood_plank`) early and eliminated all on-impact `createObject('TSStatic')` allocations. Rebuilt `water_geyser.dae` from 400 tris (56 KB) to 116 tris (17 KB), removed expensive clearcoat & shadow-casting from translucent `tdu_water_spray`, and throttled `setScale()` updates (0.03 ms impact burst, 0.009 ms/frame geyser animation).

---

# TDU Earth — Running Changelog

All notable updates to **Test Drive Unlimited: Earth** are tracked here in reverse chronological order.

---

## TDU Earth 1.4.7

- **Workshop Build Studio (Three 5-Tier Lines):** Rebuilt the Workshop around **Street**, **Overland**, and **Grand Tour** (migrating old Drag builds automatically), with five tiers each, a live comparison stat card, career payout perks, and a **100-mile (`160 km`)** capstone progression (`8 / 24 / 56 / 100 / 160 km` total, `5 / 15 / 30 / 50 km` on-line).
- **Real Live Physics Upgrades Across Every Tier:** Live tire tread grip (`+2%` to `+16%`, halved when real tire parts are fitted), anti-roll bar tuning (stiffer on Street/Grand Tour, softer sway-bar disconnects on Overland), automatic open-to-LSD differential upgrades, full thermal brake kits (torque, rotor heat capacity, venting & holding spring), lighter flywheels and lower engine friction, active multi-zone cooling, **taller final-drive gearing (`+2%` to `+28%`) with electronic speed governor unlock**, and **bulletproof RPM limiter increases (`+3%` to `+22%`)** with stretched high-RPM powerbands, matched transmission shift points, and over-rev/over-torque/thermal protection.
- **Overland Visual Kits & Per-Car Toggle:** Overland stages fit scaled roof racks, light pods, spare tires, mud flaps, and rock sliders directly onto any vehicle — with a one-click **Hide / Show visual kit** button per car right in the Build Studio (keeping all physics and perks active).
- **Automatic AWD Fallback:** Manual **Drivetrain Conversions** always take priority; if none is fitted, Overland T4–T5 and Grand Tour T5 automatically engage AWD where the car's layout allows.
- **Bash Bar Foundry (15 Front + 9 Rear Bars):** Three full lines (**Vanguard**, **Hunter**, **Breaker**) with lower-bumper rear mounting, weightless structural armor, ramming/demolition payouts, and high-contrast theme-adaptive UI across all light and dark themes.
- **Native-Smooth Breakable Environment:** Rebuilt breakable trees on native JBeam physics (`tdu_tree_prop` pool with no dense-forest phasing and heavy trunk inertia) plus destructible power poles, traffic lights, fences, bus shelters, and fire hydrants with water geysers.
- **Coastal Recovery, Texture Audit & Faster Workshop UX:** Fixed coastal **Back to road** water-plane detection on BeamNG.Earth, preloaded stock donor material banks to eliminate missing textures on modded cars (e.g., BMW E92 M3), moved Buy/Install buttons above the fold across Build Studio, Bash Bar Foundry, and Paint Shop, and added the **"Live on your car right now"** hardware readout.

## TDU Earth 1.4.6

- Back to road looks for solid roads within 120 meters and checks nearby dry ground if there is no safe road. Recovery checks for obstacles and waits for the vehicle to settle.
- Stage without preloading uses the course GPS stops immediately. Full preloading remains available. The time trial HUD switches to the active race at GO.
- Dealership scans recover from broken vehicle filters. Browse by brand, see 60 cars per page and find new purchases under your Hero Cars.
- The vehicle update adds 17 downloadable archives and keeps original-source downloads separate. Prices use 2025 US dollars, with estimates where factory data is unavailable.
- Select an eligible owned police car or a loaner. Escape missions can end in arrest. Timed deliveries start counting down on acceptance.
- A7 progression, cockpit seating, auction rotation and used inventory have been updated.
- An optional local car combiner and reversible uninstaller are included.

## TDU Earth 1.4.5 — The Boundless update

Route preloading, road-aligned staging tents, countdowns, world map routes and finish results were added. [Release details](https://github.com/BigPete0307/Test-Drive-Unlimited---Earth---A-Beam.NG-Earth-Plug-In/releases/tag/v1.4.5)

## Rental Emporium Update — Showroom Clearance & Garage Sorting
- **Rented cars sort to the bottom of the garage** automatically (under every sort option).
- **New Rental perk: Showroom Clearance & Fleet Turnover (5 levels)** lowers the miles you must drive each owned car before buying another: 25 -> 20 -> 15 -> 10 -> 5 -> 0 mi (Lv 5 removes the gate).
- **Prestige:** the mileage gate is already removed permanently by Prestige, so this perk shows greyed out as "Unlocked via Prestige" and cannot be purchased.

## Car Update v1.4.2 — HQ, Real-Life & Traffic Vehicle Pack (38 Additions)
- **Real-World & Traffic Additions:** Added `1963 Volkswagen Bug`, `Improved Lamborghini Gallardo`, `1971–1974 Dodge Charger`, `2001–2006 Cadillac Escalade`, `Volvo V60 (II) v5.1`, `1980s VW Golf MK1`, `BMW X3 (F97) v1.4`, `VW Passat / Santana`, `2018 Bentley Bentayga`, and `Agent's Simplified Realistic Traffic (EU + JP)`.
- **High-Quality BeamNG Repository Additions:** Added `2020 Hirochi CCF Rework`, `2022 Procyon Vela`, `2022 Procyon Centauri`, `1989–94 Procyon Avior`, `KLJP + KLJP Core`, `Ibishu Saga`, `ETK 800 Coupe & Ute`, `Bruckell Bastion Wagon`, `Ibishu BX Ute / Gavril Huntsman`, `Ibishu CrossSport`, `Ibishu Prodigy`, `1998 Gavril Barstow IV`, `European Ibishu Pessima`, `Bolide Expansion & 320-Turbo & V10 Evoluzione`, `1983 ETK I`, `1998 Grand Marshal Facelift`, `Cherrier FCV Wagon & Vivace SV`, `1986–87 Gavril H-Series`, `6x6 D-Series`, and `D15 Bandito`.
- **GitHub Overhaul:** Fixed repository spelling (`Test-Drive-Unlimited---Earth---A-Beam.NG-Earth-Plug-In`), pinned 1-click installer & direct car pack downloads at the top of `README.md`, and overhauled the in-game interactive **Guide** to walk live through all 13 menus.

## v1.4.1 — "The Economy Update"
### Major Additions
- **Rental Emporium (Unlocks at Level 30 under Garage):**
  - Buy into the rental business for `$500,000` (starting with a Dirt Corner Lot & 1 slot) and expand slot-by-slot up to **1,000 lots**.
  - **14 Progressive Venue Visuals:** Facility artwork evolves every 10 lots up to `100`, then at `250`, `500`, and `1,000` lots (ending at the 50-story Sovereign Skyscraper).
  - Rent out idle non-Hero garage cars at proportionate hourly rates based on vehicle value, HP, class, Concierge upgrades, and Emporium Reputation (`1.0★–5.0★`).
  - Early contract recall charges a breach penalty; **Hero Cars** and active cars are protected.
  - **5 Upgradeable Business Departments:** Detailing & Turnaround Bay, Client Screening & Insurance, Concierge & VIP Marketing (unlocks 6h leases), GPS Telemetry & Roadside Care, and Express Billing & Night Vault (extends offline window up to 24h + Direct Deposit).
  - **Fleet Automation Manager (Unlocks at 100 Lots):** Automatically filter & dispatch eligible non-Hero garage cars by class, HP, value, reserve buffer, and sort priority.

### World, Career & UI Improvements
- **Expanded O‘ahu Delivery Tour (`us_hi_oahu`):** Full 26-stop (25-leg) around-the-island route including H-1 West, West Side, **Ka‘ena Point (Off-Road)** → **Mokulē‘ia**, Wahiawā, North Shore, North-East coast, H-3 tunnel crossing, Windward coast, and **Waikīkī** finale (preserving legs 1–8).
- **Detailed Engine Specs on Every Car:** Spec sheets now display engine layout, displacement, and aspiration (e.g. `Inline-4`, `Inline-6`, `V8`, `Flat-4`, `Naturally Aspirated`, `Turbocharged`, `Supercharged`, `Electric`) with fixed `.pc` electric detection.
- **Resolution-Adaptive UI Scaling:** Automatically scales down on 1080p / 900p / 720p screens and narrows Paint & Tuner panels so you can clearly see your car while modifying it.
- **Last-Location Save & Restore:** Saving/switching slots remembers your coordinates and automatically teleports you back on load.
- **Grand Tours UX & MP Polish:** Completed tour legs stay hidden until pack Prestige completes; removed persistent MP notice banner; disabled fuel consumption by default in multiplayer (`fuelModeMp`); reduced ramming/bash bar node mass (`14 kg` / `24 kg` capped per-node) to prevent front-end collapse.
- **Music Helper & Singleplayer Mod Auto-Activation:** Music Helper restores browser mixer volume to `100%` when BeamNG closes; added `Activate-All-Mods.ps1` + launcher/in-game hooks to re-enable mods when returning to Singleplayer.

---

## v1.4 — "The Refined Update"
- **Competitive & Fair AI 2.0:** Frame-1 grid launch response, Turn-1 staggered apex racing lines, tighter road-corridor discipline, and 100% Fair Finish Rule (catchup tapers to zero before the finish).
- **8-Tier AI Racing Ladder & Unified Live Generator:** 48 progressive AI events unlocking 8 prize cars and 4 AI Ladder Trophy Paints, plus unified 1v1 AI Duels & Time Trials.
- **Prestige Summit Estates & Car Gambler Hardening:** Earned Prestige Summit Estates carry across every Prestige as free Fast-Travel hubs; +1 Car Gambler spin per Prestige.
- **Precision, Polish & Refinements:** Top-level Front Bash Bar tab in Workshop, Client Car Deliveries (43 custom mod cars + 5 tier prizes), 3D shotgun delivery parcels, Concours Auction Featured Reserve Lot #1, Timed Express Load Ladder, Full GPS Route toggle, Build 9 windowless YouTube Music helper, and Spotlight v3.

---

## v1.3.0 — "The Pete-Update"
- **4× Ultra-HD Big Pete 3D Driving Avatar** (`4096×4096` head maps, `2048×2048` Hawaiian & Navy Khaki outfits).
- **F.R.I.M. (Free Ride Instant Money)** with Xbox controller `A` quick-cash and clean landing jump bonuses.
- **6-Tier Custom Illustrated "TDU World" License Plates** & **Workshop Loadout Studio** with full 8-box Vehicle Stat Sheet.
