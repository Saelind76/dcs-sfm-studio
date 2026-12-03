# Changelog — DCS WWII SFM Studio

Newest version first. The version number follows the DCS WWII SFM Master Suite sheet that the server uses.

## v2.6 — 2026-12-03

Built from AI flight tests in DCS on the [PTO'43] Modpack aircraft, with ED's P-51D as the control. With the
new values, 13 of 14 test aircraft fly within 5 % of their historical top speed, at sea level and at critical
altitude. The goal is real performance from real data: each aircraft keeps its own character, with no
per-aircraft "AI tuning factors".

### Engine
- **Power is now the real takeoff power** (in W). The server converts it into the `N_indic_0` that DCS expects,
  scaled like the Merlin of ED's P-51D. Before, the field asked for an indicated power.
- **New "Supercharger type" option** in CUSTOM engines: single stage, two stage / high altitude, or single stage
  for low altitude. It sets `k_adiab_1`, `k_adiab_2` and `k_after_cool` following ED's own aircraft. "Manual" keeps
  your own values.
- **Friction losses scale with engine power.** With ED's fixed values, low-power engines lost too much power
  in the AI.

### Aerodynamics
- **New "Cx0 trim" field** in CUSTOM aircraft (Coefficients tab): multiplies the whole Cx0 column. Catalog
  aircraft carry the drag corrections measured in flight (Ki-44, Ki-61, Ki-45, B6N2, F4F, F6F).

### Generated Lua
- `V_max_sea_level` and `V_max_h` are now 250 and 212 m/s, like ED's aircraft. With the real top speed there,
  the AI could never reach it. The real values stay in the comment.
- `N_fr_0` and `N_fr_1` are scaled with power, and `k_adiab` values keep all their decimals.

### Catalog
- **66 aircraft and 37 engines.** New: AT-6D Texan, D4Y2 Suisei Model 12, P&W R-1340-AN-1 Wasp,
  Aichi Atsuta 32, Wright R-1820-60 Cyclone 9.
- **SBD-5 Dauntless** now uses its real engine, the Wright R-1820-60 (it had the R-2600).

### Results
- New cards for `N_indic_0`, supercharger type and Cx0 trim.

### Note for "My Hangar"
- Engines saved with v2.45 hold the old indicated power in the power field. Before compiling them with v2.6,
  enter the real takeoff power there.

## v2.45 — 2026-11-25

First public release.
- Catalog mode with 64 WWII aircraft (PTO / ETO filter) and quick overrides.
- Modder mode for custom aircraft and engines.
- My Hangar: save, export and import your custom aircraft and engines (stored only in your browser).
- Results: summary metrics, drag polar, 10-point Mach table and the generated Lua (copy or download).
