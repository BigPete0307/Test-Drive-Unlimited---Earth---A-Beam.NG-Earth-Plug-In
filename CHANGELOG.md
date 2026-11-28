# TDU Earth 1.4.1 — "The Economy Update"

## Major Additions
- **Rental Emporium (Unlocks at Level 30 under Garage):**
  - Buy into the rental business for `$500,000` (starting with a Dirt Corner Lot & 1 slot) and expand slot-by-slot up to **1,000 lots**.
  - **14 Progressive Venue Visuals:** Facility artwork evolves every 10 lots up to `100`, then at `250`, `500`, and `1,000` lots (ending at the 50-story Sovereign Skyscraper).
  - Rent out idle non-Hero garage cars at proportionate hourly rates based on vehicle value, HP, class, Concierge upgrades, and Emporium Reputation (`1.0★–5.0★`).
  - Early contract recall charges a breach penalty; **Hero Cars** and active cars are protected.
  - **5 Upgradeable Business Departments:** Detailing & Turnaround Bay, Client Screening & Insurance, Concierge & VIP Marketing (unlocks 6h leases), GPS Telemetry & Roadside Care, and Express Billing & Night Vault (extends offline window up to 24h + Direct Deposit).
  - **Fleet Automation Manager (Unlocks at 100 Lots):** Automatically filter & dispatch eligible non-Hero garage cars by class, HP, value, reserve buffer, and sort priority.

## World, Career & UI Improvements
- **Expanded O‘ahu Delivery Tour (`us_hi_oahu`):** Full 26-stop (25-leg) around-the-island route including H-1 West, West Side, **Ka‘ena Point (Off-Road)** → **Mokulē‘ia**, Wahiawā, North Shore, North-East coast, H-3 tunnel crossing, Windward coast, and **Waikīkī** finale (preserving legs 1–8).
- **Detailed Engine Specs on Every Car:** Spec sheets now display engine layout, displacement, and aspiration (e.g. `Inline-4`, `Inline-6`, `V8`, `Flat-4`, `Naturally Aspirated`, `Turbocharged`, `Supercharged`, `Electric`).
- **Resolution-Adaptive UI Scaling:** Automatically scales down on 1080p / 900p / 720p screens and narrows Paint & Tuner panels so you can clearly see your car while modifying it.
- **Last-Location Save & Restore:** Saving/switching slots remembers your coordinates and automatically teleports you back on load.
- **Grand Tours UX & MP Polish:** Completed tour legs stay hidden until pack Prestige completes; removed persistent MP notice banner; disabled fuel consumption by default in multiplayer (`fuelModeMp`); reduced ramming/bash bar node mass (`14 kg` / `24 kg` capped per-node) to prevent front-end collapse.
- **Music Helper & Singleplayer Mod Auto-Activation:** Music Helper restores browser mixer volume to `100%` when BeamNG closes; added `Activate-All-Mods.ps1` + launcher/in-game hooks to re-enable mods when returning to Singleplayer.
