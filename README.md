# Grid-Connected 2.64 MVA Solar PV Park – Design & PSCAD Modelling

**EE4340 – Microgrids · Design Project · Group 07**
Department of Electrical Engineering, University of Moratuwa

## Team

| Name | Index No. |
|------|-----------|
| Hansaka P.V.A. | 220210P |
| Gunarathna A.S.M.K.B. | 220184L |

## Overview

Design and simulation of a 2.64 MVA grid-connected solar PV park operating as a
grid-following source, located in Anuradhapura, Sri Lanka.

- **PV module:** Trina Solar TSM-NEG19RC.20 (635 Wp class)
- **Inverter:** Sungrow SG110CX-P2 (110 kW AC)
- **Layout:** 24 inverters × 12 strings × 18 modules = **5,184 modules** (≈ 3.29 MWp DC, DC/AC ratio ≈ 1.25)
- **Land area:** ≈ 35,008 m² (≈ 8.65 acres) at GCR 0.40
- **Estimated annual energy:** ≈ 5,133 MWh (hand calculation)
- **Verification:** PVsyst simulation, and PSCAD/EMTDC modelling

## Repository structure

```
.
├── docs/
│   ├── report/
│   │   └── Group_07_Design_Project_Report.pdf   # Final project report
│   └── assignment/
│       └── Design_Project_Brief.pdf             # Assignment brief
├── simulation/
│   └── pscad/
│       ├── Group_07_C_part_i_constant_pf.pscx   # Part C(i): constant PF, varying irradiance & temperature
│       └── Group_07_C_part_ii_volt_watt.pscx    # Part C(ii): Volt-Watt control (IEEE 1547-2018)
├── data/
│   ├── solar_data.csv                           # Recorded daily irradiance & temperature (1-min resolution)
│   └── Group_07_solar_data.txt            # Same data time-scaled for PSCAD input
├── .gitignore
└── README.md
```

## Simulation files

| File | Description |
|------|-------------|
| `Group_07_C_part_i_constant_pf.pscx` | Solar park as a grid-following source in constant power factor mode, driven by the recorded irradiance/temperature profile. Studies: irradiance ramp-up, ramp-down, high-irradiance period, intermittency. |
| `Group_07_C_part_ii_volt_watt.pscx` | Volt-Watt (voltage–active power) ancillary-service control following IEEE 1547-2018. |

**Requirements:** PSCAD v5.0.2 (EMTDC) with a Fortran compiler.

**Running:** Open a `.pscx` file in PSCAD. The irradiance/temperature input files are
read from `data/Group_07_solar_data.txt` (Part C(i)). If PSCAD cannot find it, update the file path in the
data-reader component to point to
`data/Group_07_solar_data.txt`.

## Data

- `solar_data.csv` – `time, irradiance (W/m²), air_temperature (°C)`, 1-minute samples for one day (starting 12/9/2015 00:01).
- `Group_07_solar_data.txt` – the same 1,440 samples with time expressed in simulation seconds for use in PSCAD.

## Report

The full report (calculations, PVsyst verification, PSCAD results and discussion) is in
[`docs/report/Group_07_Design_Project_Report.pdf`](docs/report/Group_07_Design_Project_Report.pdf).
