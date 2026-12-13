# TDU Earth 1.4.8

- **Bulletproof Time Trial & Race Checkpoint Navigation:** Locked BeamNG.Earth's GPS 1:1 to your exact active checkpoint sequence with a self-healing sync watchdog and auto-catch-up, widened highway gates to **42 m** (**45 m** in tunnels) with high-speed segment sweep & geographic fallback, tightened road-snap to **18 m** so gates never jump onto the opposite carriageway, added Quick-Start road polyline hydration, live HUD gate distance + missed-gate alerts, rebase-proof compass bearings, and 450 m / 3 km beacons.
- **Realistic 9.0 m Breakaway Light Poles & Zero-Lag Hydrants:** Added a dedicated 9.0 m / 90 kg breakaway streetlamp/lantern JBeam tier (`pole.pc`) with realistic slip-base shear and aero whip-damping so light poles topple naturally without pancaking compact cars, plus pre-warmed prop debris pools and a 3.4x lighter shadow-free `water_geyser` eliminating hydrant impact lag.
- **Workshop Build Studio (Three 5-Tier Lines):** Rebuilt the Workshop around **Street**, **Overland**, and **Grand Tour** (migrating old Drag builds automatically), with five tiers each, a live comparison stat card, career payout perks, and a **100-mile (`160 km`)** capstone progression (`8 / 24 / 56 / 100 / 160 km` total, `5 / 15 / 30 / 50 km` on-line).
- **Real Live Physics Upgrades Across Every Tier:** Live tire tread grip (`+2%` to `+16%`, halved when real tire parts are fitted), anti-roll bar tuning (stiffer on Street/Grand Tour, softer sway-bar disconnects on Overland), automatic open-to-LSD differential upgrades, full thermal brake kits (torque, rotor heat capacity, venting & holding spring), lighter flywheels and lower engine friction, active multi-zone cooling, **taller final-drive gearing (`+2%` to `+28%`) with electronic speed governor unlock**, and **bulletproof RPM limiter increases (`+3%` to `+22%`)** with stretched high-RPM powerbands, matched transmission shift points, and over-rev/over-torque/thermal protection.
- **Overland Visual Kits & Per-Car Toggle:** Overland stages fit scaled roof racks, light pods, spare tires, mud flaps, and rock sliders directly onto any vehicle — with a one-click **Hide / Show visual kit** button per car right in the Build Studio (keeping all physics and perks active).
- **Automatic AWD Fallback:** Manual **Drivetrain Conversions** always take priority; if none is fitted, Overland T4–T5 and Grand Tour T5 automatically engage AWD where the car's layout allows.
- **Bash Bar Foundry (15 Front + 9 Rear Bars):** Three full lines (**Vanguard**, **Hunter**, **Breaker**) with lower-bumper rear mounting, weightless structural armor, ramming/demolition payouts, and high-contrast theme-adaptive UI across all light and dark themes.
- **Native-Smooth Breakable Environment:** Rebuilt breakable trees on native JBeam physics (`tdu_tree_prop` pool with no dense-forest phasing and heavy trunk inertia) plus destructible power poles, traffic lights, fences, bus shelters, and fire hydrants with water geysers.
- **Coastal Recovery, Texture Audit & Faster Workshop UX:** Fixed coastal **Back to road** water-plane detection on BeamNG.Earth, preloaded stock donor material banks to eliminate missing textures on modded cars (e.g., BMW E92 M3), moved Buy/Install buttons above the fold across Build Studio, Bash Bar Foundry, and Paint Shop, and added the **"Live on your car right now"** hardware readout.

TDU Earth 1.4.8 for Windows

Close BeamNG.drive, BeamMP, and BeamNG.Earth. Extract the whole ZIP to a writable folder.
Keep the folder for verification and rollback. The update assumes you already have BeamNG.Earth and the base collection.

1. Run Update TDU only.cmd if you already have the 1.4.6 car collection installed (works offline in ~20 seconds).
2. Run INSTALL TDU EARTH.cmd for a full career + car update install (downloads the 1.4.6 car archives and original-source vehicles if not already present; allow at least 100 GB free for staging and backups).
3. Run VERIFY_INSTALL.cmd at any time to confirm all 605 runtime files match this release byte-for-byte.
4. Restart the game and check for 1.4.8 in the TDU Career Hub header.

Optional single car mod
After installing the cars, close the game and launcher, ensure Python 3.10+ is installed, and run Combine installed cars.cmd (requires ~60 GB extra free space). Keep the combined ZIP private. Run Restore individual cars.cmd before updating or removing cars.

Removal
Use UNINSTALL TDU EARTH.cmd to remove the runtime and custom driver. RESTORE TDU EARTH.cmd reverses that action. See Uninstall instructions.txt for details.

See CAR_CREDITS.md for the source vehicle projects.
