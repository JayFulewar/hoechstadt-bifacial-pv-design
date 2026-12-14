# Utility-Scale Bifacial PV Site Screening & Yield Study — Höchstadt (15.65 MWp)

Spatial screening and energy yield simulation for a ground-mounted fixed-tilt bifacial PV plant across two agricultural parcels adjacent to the A3 Autobahn corridor near Höchstadt an der Aisch, Bavaria, Germany (`49.7201° N, 10.8366° E`).

![Site Overview Map](qgis/exports/hoechstadt_site_map.png)

## Workflow
1. **GIS Site Screening (`qgis/`):** Delineated the two parcels along the A3 corridor, applied setback/exclusion buffers, and determined net buildable area.
2. **3D Array Layout & Near Shadings (`pvsyst/`, `figures/`):** Modeled `526` south-facing sheds (`20°` tilt, `0°` azimuth, `9.50 m` row pitch, `24.1%` GCR) with string-level electrical shading (`75%` electrical effect).
3. **Bifacial Yield Simulation (`report/`):** Simulated hourly annual generation in PVsyst V8.1.9 using PVGIS TMY weather data and a 2D unlimited-sheds bifacial model.

## Simulation Results (`Final_Variant`)

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Nominal DC Capacity (`Pnom, DC`)** | `15.65 MWp` (`15,654 kWp`) | `25,248` × `620 Wp` Jinko N-type bifacial TOPCon modules |
| **Nominal AC Capacity (`Pnom, AC`)** | `12.67 MWac` (`12,672 kWac`) | `36` × `SG350-HX-20` string inverters (`1.24` DC/AC ratio) |
| **Annual Grid Injection (`E_Grid`)** | `19,223,874 kWh/yr` | `19.22 GWh/yr` net delivered to grid |
| **Specific Yield** | `1,228 kWh/kWp/yr` | `3.36 kWh/kWp/day` average |
| **Bifacial Performance Ratio (`PRBifi`)** | `87.53%` | Primary efficiency metric including rear-side irradiance |
| **Standard Performance Ratio (`PR`)** | `92.86%` | Front-irradiance-referenced PR (`E_Grid` vs. front `GlobInc`) |
| **Inverter Overload Clipping** | `0.80%` | `2.306 GWh` operating in the top `100 kW` power bin |

## System & Loss Parameters

| Category | Parameter | Specification |
| :--- | :--- | :--- |
| **Site & Climate** | Location / Elevation | `49.7201° N, 10.8366° E`, `200 m` a.s.l. (Höchstadt, Bavaria) |
| | Weather Dataset | PVGIS TMY (`GlobHor`: `1,166.3 kWh/m²/yr`, `T_Amb`: `9.76 °C`) |
| | Plane-of-Array Irradiance | `GlobInc`: `1,322.6 kWh/m²/yr` (`+13.4%` transposition gain) |
| **PV Array & Layout** | Module Model | Generic `JKM-66HL4M-BDV-620` (`620 Wp`, `22.95%` STC eff.) |
| | String Configuration | `1,052` strings × `24` modules in series (`68,200 m²` module area) |
| | Tilt / Azimuth / Pitch | `20°` tilt / `0°` azimuth / `9.50 m` pitch (`24.1%` GCR) |
| **Bifacial Model** | Model & Geometry | 2D Unlimited Sheds (`0.80 m` height, `6.1°` limit profile angle) |
| | Rear-Side Parameters | `0.80` bifaciality, `0.20` ground albedo, `5.0%` rear shading, `10.0%` rear mismatch |
| **Loss Assumptions** | Optical & Array Losses | `1.0%` soiling, `-0.75%` module quality, `0.50%` LID, `2.00%` module mismatch, `1.50%` DC wiring loss at STC, `Uc = 20.0 W/m²·K` |

## Deliverables
- **Full PVsyst Report:** [`report/Hoechstadt_15.65MWp_PVsyst_Report.pdf`](report/Hoechstadt_15.65MWp_PVsyst_Report.pdf)
- **QGIS Project & Parcel Layers:** [`qgis/hoechstadt_a3_site_screening.qgz`](qgis/hoechstadt_a3_site_screening.qgz)
- **PVsyst Project Files:** [`pvsyst/`](pvsyst/)

| 3D Two-Parcel Layout | Energy Loss Waterfall |
| :---: | :---: |
| ![3D Layout](figures/3d_shading_scene.png) | ![Loss Diagram](figures/loss_diagram.png) |

## Technical Notes & Scope
- **`PRBifi` (`87.53%`) vs. `PR` (`92.86%`):** Standard `PR` divides total bifacial electricity output by front-only irradiance (`GlobInc`), inflating the ratio above `92%`. `PRBifi` includes effective rear-side irradiance (`96 kWh/m²/yr` × `0.80` bifaciality) in the denominator and serves as the physically consistent efficiency metric.
- **Scope:** Simulated in PVsyst V8.1.9 Evaluation Mode as a pre-feasibility design study; bankable EPC modeling would incorporate site-specific AC/MV cable losses, system unavailability (`~0.8%–1.0%`), wind-dependent thermal coefficients (`Uv`), and DSO grid-connection constraints.
