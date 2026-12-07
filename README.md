# Trincomalee & Lower Mahaweli 2D Flood Model — Version 01 (Prototype)

**Status:** Version 01 — Baseline Hydrodynamic Prototype (10–22 August 2022 Flood Event)

## Overview
This repository hosts the Version 01 web showcase for a 100 m resolution 2D compound hydrodynamic flood inundation model built with **Deltares SFINCS (v2.5.0)** for the Lower Mahaweli River floodplain and Trincomalee District, Sri Lanka.

## Version 01 Baseline Specifications & Outputs
- **Simulation Event:** 10–22 August 2022 (12-day flood wave, hourly map outputs)
- **Peak Upstream Inflow:** 2,561 m³/s (GEOGLOWS v2 streamflow reanalysis, Reach ID `110861285`)
- **Coastal Boundary Condition:** +0.35 m constant Bay of Bengal / Koddiyar Bay water level
- **Topography & Roughness:** Bare-earth MERIT DEM (v1.0.3) at 100 m grid resolution (`n = 0.04` land, `n = 0.02` coastal/channel)
- **Simulated Flooded Area:** 279.46 km² (depth > 0.05 m)
- **Mean Flood Depth:** 1.48 m (typical floodplain inundation: 1–3 m)

## Key Strengths
- **Data-Scarce Applicability:** Demonstrates rapid 2D flood modeling using 100% open global datasets without requiring dense local gauge networks.
- **High-Resolution Downscaling:** Translates coarse global river discharge reanalysis into Divisional Secretariat (DS) and village-scale inundation dynamics.
- **Compound Physics:** Captures dynamic flood-wave propagation across the Lower Mahaweli delta alongside coastal backwater effects.

## Version 01 Limitations & Roadmap (Version 02+)
- **Forcing & Boundary Simplifications:** Version 01 relies on uncalibrated global streamflow reanalysis, a static coastal surge level, and excludes direct spatially distributed rainfall and upstream Mahaweli reservoir/tank operations.
- **Planned Version 02 Upgrades:**
  1. Calibration and validation against Department of Irrigation (DOI) gauge observations and Sentinel-1 SAR satellite flood extents (`CSI`, `POD`, `FAR`).
  2. Integration of upstream reservoir release rules, local irrigation tanks, and gridded rainfall forcing.
  3. Multi-scenario return-period hazard mapping (10-, 25-, 50-, and 100-year events) with Divisional Secretariat (DS) exposure statistics.
