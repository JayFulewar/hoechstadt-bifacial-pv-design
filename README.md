# Utility-Scale Bifacial PV Site Screening & Yield Study — Höchstadt (15.65 MWp)

Spatial screening and energy yield simulation for a ground-mounted fixed-tilt bifacial PV power plant across two non-contiguous agricultural parcels adjacent to the A3 Autobahn corridor near Höchstadt an der Aisch, Bavaria, Germany (`49.7201° N, 10.8366° E`).

![Site Screening Map](Site_Screening/site_screening_map.png)

## Engineering Workflow
1. **GIS Site Screening (`Site_Screening/`):** Delineated the two parcels along the A3 corridor in QGIS, applied setback/exclusion buffers, and calculated net buildable area.
2. **3D Array Layout & Near Shadings (`pvsyst/`):** Modeled `526` south-facing sheds (`20°` tilt, `0°` azimuth, `9.50 m` row pitch, `24.1%` GCR) with string-level electrical shading (`75%` electrical effect).
3. **Bifacial Yield Simulation (`Hoechstadt_A3_Bifacial_PV_Report.pdf`):** Simulated hourly annual generation in PVsyst V8.1.9 using PVGIS TMY meteorological data and a 2D unlimited-sheds bifacial irradiance model.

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

## System & Meteorological Parameters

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
| **Loss Assumptions** | Optical & Array Losses | `1.0%` soiling, `-0.75%` module quality, `2.00%` module mismatch, `0.10%` string mismatch, `1.50%` DC wiring loss at STC, `Uc = 20.0 W/m²·K` |

## Repository Structure & Deliverables
- **PVsyst Simulation Report:** [`Hoechstadt_A3_Bifacial_PV_Report.pdf`](Hoechstadt_A3_Bifacial_PV_Report.pdf)
- **PVsyst Project & Variant Files:** [`pvsyst/Hoechstadt_A3_Bifacial_PV.PRJ`](pvsyst/Hoechstadt_A3_Bifacial_PV.PRJ) | [`pvsyst/Hoechstadt_A3_Bifacial_PV.VC2`](pvsyst/Hoechstadt_A3_Bifacial_PV.VC2)
- **QGIS Site Screening Map:** [`Site_Screening/Site_Screening_Map.pdf`](Site_Screening/Site_Screening_Map.pdf)
- **QGIS Project & Geopackage:** [`Site_Screening/site_screening.qgz`](Site_Screening/site_screening.qgz) | [`Site_Screening/site_screening.gpkg`](Site_Screening/site_screening.gpkg)
- **Summary Metrics:** [`Site_Screening/site_metrics.csv`](Site_Screening/site_metrics.csv)
- **Meteorological Input File:** [`Wearther_Data/Hoechstadt_A3_Corridor_PVGIS_API_TMY.MET`](Wearther_Data/Hoechstadt_A3_Corridor_PVGIS_API_TMY.MET)

## Technical Notes & Modeling Scope
- **`PRBifi` (`87.53%`) vs. `PR` (`92.86%`):** Standard `PR` divides total bifacial electricity output by front-only irradiance (`GlobInc`), inflating the ratio above `92%`. `PRBifi` accounts for effective rear-side irradiance (`96 kWh/m²/yr` × `0.80` bifaciality) in the denominator and serves as the physically consistent efficiency metric.
- **Scope:** Simulated in PVsyst V8.1.9 Evaluation Mode as a pre-feasibility design study; bankable EPC modeling would incorporate site-specific AC/MV cable losses, system unavailability (`~0.8%–1.0%`), wind-dependent thermal coefficients (`Uv`), and DSO grid-connection constraints.
