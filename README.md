# Wirewalker NOPP Amazon (Odara) — calibrations

*[insert description here]*

```bash
pixi run all
```

## Contents

```
Wirewalker_Calibrations_NOPP_Amazon/
├── README.md
├── LICENSE
├── pixi.toml / pixi.lock           # environment (pixi, conda-forge)
├── ww_chl_calibration_RBR.ipynb      # RBR chl fluorescence + backscatter calibration -> L3 netCDF
├── ww_suna_nitrate_L3.ipynb          # SUNA nitrate: raw csv -> TSP correction -> bottle calibration -> L3 netCDF
├── ww_merge_suna_concerto.ipynb      # SUNA nitrate binned onto the Concerto L3 grid + synthetic nitrate from sigma0
└── data/
    ├── Odara_NOPPAmazon_RBR_L3_grid1m_30min.nc
    ├── Odara_INSTRUMENT_L2_upcast_grid0.5m.nc
    ├── CalCastShallow_down_binned.csv
    ├── CalCastShallow2_Cast6_down_binned.csv
    ├── locations_1793300481324.csv
    ├── MOD_Amazon_Nutrients_Oct_2026.xlsx
    ├── SNA2623A.CAL
    ├── SUNA_CSV/                     # 63 files, C0000001_pro.csv ... C0000063_pro.csv
    └── SUNA_CSV_ABS/                 # 63 files, C0000001-ABS_pro.csv ... C0000063-ABS_pro.csv
```

## Processing chain

```
RBR Concerto .rsk ──PyWirewalker──► L2 upcast grid (0.5 m) ──────────────────────────┐
                                └─► L3 grid (1 m × 30 min)                            │
                                       │                                              │
                                       ▼                                              ▼
SUNA .BIN ──SharedNitrate──► SUNA_CSV/ + SUNA_CSV_ABS/ ──────────────► ww_suna_nitrate_L3.ipynb
                                       │                                              │
ship CTD + bottles ────────► ww_chl_calibration_RBR.ipynb                             │
                                       │                                              │
                                       ▼                                              ▼
                    Odara_NOPPAmazon_RBR_Concerto_Level3.nc        Odara_NOPPAmazon_SUNA_nitrate_Level3.nc
                                       └──────────────► ww_merge_suna_concerto.ipynb ◄┘
                                                                     │
                                                                     ▼
                                              Odara_NOPPAmazon_Concerto_SUNA_Merged_Level3.nc
                                              (gridded nitrate + synthetic nitrate from σ₀)
```

PyWirewalker ([`missioncreep11/PyWirewalker`](https://github.com/missioncreep11/PyWirewalker)) and the SUNA `.BIN` → csv export (Sea-Bird SharedNitrate) run outside this repository; their outputs are the inputs in `data/`.

## Notebooks

All three notebooks read every path from one `BASE` variable in their configuration cell (`'data/'`, relative to the notebook), and write output only when `WRITE_OUTPUT = True`. Run them in order: chl → SUNA → merge. The merge notebook reads the L3 files the first two write (`pixi run all` does this).

### `ww_chl_calibration_RBR.ipynb`

Calibrates the Wirewalker RBR chlorophyll fluorescence and backscatter.

| Step | What it does |
|---|---|
| 1 | Loads the PyWirewalker L3 grid (1 m × 30 min) and interpolates GPS positions onto it |
| 2 | Compares bottle chl-a (calibration cast 1) with the ship CTD fluorometer and the first WW profile, matching bottles in σ₀ |
| 3 | Checks calibration cast 2; it is **not used** (too far in time from the nearest WW profile, poor density match) |
| 4 | Dark offset (mean raw chl-fl, 200–300 m) and a slope through the origin → calibrated chl-fl, with a summary box of the fit statistics |
| 5 | Backscatter at 700 nm: seawater scattering removed (Zhang et al. 2009) → b_bp(700), running-median smoothed field and spikes |
| 6 | Diagnostic plots of chl-fl vs. PAR |
| 8 | Optional: writes `Odara_NOPPAmazon_RBR_Concerto_Level3.nc` |

Bottle chl-a values are entered in the configuration cell (`BOT1`, `BOT2`), not read from a file.

**Method**
- *Bottle matching.* Each bottle depth is given σ₀ from ship CTD cast 1; the WW value is taken at the nearest σ₀ on the first WW profile (`MATCH_METHOD = 'matlab'` reproduces the MATLAB script; `'matlab_fixed'` and `'tol'` are alternatives compared in a table in the notebook).
- *Calibration.* chl-fl = s·(raw − dark). The dark is the mean raw chl-fl between 200 and 300 m on the first WW profile; s is a least-squares slope through the origin of bottle chl-a against dark-subtracted WW chl-fl.
- *QC.* Values below −0.05 µg L⁻¹ or above 3 µg L⁻¹ are set to NaN, values between −0.05 and 0 to 0, and the last 62 time bins (31 h) are masked.
- *Backscatter.* b_bp(700) = 2πχ(β − β_sw), with β_sw from Zhang et al. (2009) at the RBRtridente centroid angle (120°) and χ_p(120°) = 1.097 (Sullivan & Twardowski 2009). `bb700_smooth` is a 7-bin running median along depth and `bb700_spikes` is b_bp minus the smoothed field.

**Result (current data):** dark = 0.0462 ± 0.0030; s = 0.720 ± 0.044 (95% CI 0.61–0.83), R² = 0.97, RMSE = 0.04 µg L⁻¹, n = 6. The 5, 12 and 44 m bottles matched WW bins at PAR > 24 µmol m⁻² s⁻¹ and may be affected by non-photochemical quenching.

**Output:** `Odara_NOPPAmazon_RBR_Concerto_Level3.nc`, written to the same folder as the L3 input. It is a copy of the L3 file with:
- `chlorophyll_a` renamed to `chlfl_raw` and `backscatter` to `bb700_uncorrected`
- new variables `chlfl`, `bb700`, `bb700_smooth`, `bb700_spikes`, `latitude` and `longitude`

### `ww_suna_nitrate_L3.ipynb`

Processes the SUNA nitrate from the raw csv files through to a Level 3 product. It combines two earlier MATLAB scripts: the upcast script (after Zheng et al., PNAS, 2023) and `SUNA_TSP_WW.m`. On this dataset it reproduces their results to within ~1×10⁻⁵ µM.

| Step | What it does |
|---|---|
| 1 | Reads `SUNA_CSV/` (`Original NO3`), keeps the deployment chunk, drops zeros and values ≤ −5 µM |
| 2 | Builds the RBR record from the PyWirewalker L2 upcast grid, interpolates pressure, T, S and σ₀ to the SUNA, and keeps upcasts only (port of `get_ctd_2G_SUNA_WW.m`) |
| 3 | Reads `SNA2623A.CAL` and the SATNABS absorbance frames in `SUNA_CSV_ABS/`, and matches each frame to an upcast sample in time |
| 4 | TSP (temperature–salinity–pressure) correction from absorbance (Zheng et al. 2024; `calc_Bofu_NO3.m` math), plus QC on fit RMS, absorbance and a manual span |
| 5 | Drift baseline: per-cast 5th percentile at T ≥ 10 °C, 9-cast running median |
| 6 | Latitude and longitude from the xeos GPS |
| 7 | Bottle nitrate (cast 1) matched to WW cast 2 in σ₀ (median of the 5 nearest samples) |
| 8 | Low-nitrate temperature residual (skipped when fewer than 4 bottles are ≤ 2.5 µM) |
| 9 | Linear bottle calibration, with a summary box of the final fit statistics |
| 10–11 | Figures; optional write of `Odara_NOPPAmazon_SUNA_nitrate_Level3.nc` |

**Method**
- *Upcasts.* SUNA pressure is interpolated in time from the RBR L2 record. Pressure is low-pass filtered (3rd-order Butterworth), split where its slope changes sign, and segments where the pressure minimum follows the maximum are kept as upcasts.
- *TSP correction.* For each absorbance spectrum, the seawater (bromide) absorbance ESW(λ)·exp(Tc(λ)·(T − T_cal))·(1 − 0.0265·P/1000)·S is removed using in situ T, S and P from the RBR, then nitrate and a linear baseline are fitted to the 217–240 nm spectrum with the cal-file nitrate extinction coefficients. Frames with fit RMS > 3×10⁻³, absorbance > 0.8 at the longest wavelength, or in the manual QC span are removed.
- *Drift.* The 5th percentile of TSP nitrate in each cast (T ≥ 10 °C) is smoothed with a 9-cast running median and subtracted.
- *Bottle calibration.* Bottle cast 1 is matched to WW cast 2 in σ₀ (median of the 5 nearest samples), SUNA = a·bottle + b is fitted, and nitrate = (SUNA − b)/a. Negative values are set to 0.

**Result (current data):** SUNA = 1.151·bottle − 0.134 (R² = 0.994, n = 6); final nitrate vs bottles RMSE = 0.78 µM, MAE = 0.56 µM, bias ≈ 0, MAPE = 5.1 % (bottles ≥ 1 µM). The temperature-residual step was skipped (3 bottles ≤ 2.5 µM). The 6 and 12 m bottles match the same SUNA samples (σ₀ is nearly uniform in the mixed layer).

**Output:** `Odara_NOPPAmazon_SUNA_nitrate_Level3.nc`, written to `OUT_DIR`. It is upcast samples on a `sample` dimension:
- time, pressure, T, S, σ₀ and cast number
- nitrate at each stage: `nitrate_raw`, `nitrate_software`, `nitrate_tsp`, `nitrate_baseline`, `nitrate_tsp_baseline_corrected`, `nitrate_temp_corrected` and the final `nitrate`
- `tsp_fit_rms`, latitude and longitude
- the per-cast baseline points on a `baseline_cast` dimension
- processing settings and fit coefficients as global attributes

### `ww_merge_suna_concerto.ipynb`

Puts the SUNA nitrate on the Concerto grid and extends it with a nitrate–density relationship (Python port of `merge_SUNA_Concerto_Netcdf.m` and `density_nitrate_relationship.m`; the binned nitrate reproduces the MATLAB merged file exactly).

| Step | What it does |
|---|---|
| 1 | Bins the final SUNA nitrate (median, plus standard deviation and sample count) onto the Concerto 30 min × 1 m grid, using time bin edges and L3 pressure bin edges (depth when pressure has NaNs) |
| 2 | Fits nitrate = N_ref·exp(b·(σ₀ − σ_ref)) to every grid bin with both values (σ_ref = 26 kg m⁻³) |
| 3 | Synthetic nitrate from σ₀ over the full Concerto record, and a combined field: measured where available, synthetic elsewhere |
| 4 | Compares measured and synthetic nitrate (1:1 scatter, R², RMSE, bias, difference section) |
| 5 | Optional: writes `Odara_NOPPAmazon_Concerto_SUNA_Merged_Level3.nc` |

**Output:** `Odara_NOPPAmazon_Concerto_SUNA_Merged_Level3.nc` in `data/`. It is the Concerto L3 file with:
- `nitrate`, `nitrate_std` and `nitrate_n_obs`
- with `ADD_SYNTHETIC = True`: `nitrate_synthetic` (fit coefficients and statistics in its attributes) and `nitrate_combined`

#### Synthetic nitrate

The SUNA record ends on 2026-10-08 08:15 UTC; the Concerto record continues to 2026-10-12 12:15 UTC. To extend nitrate over the whole Concerto record, nitrate is estimated from potential density:

1. **Data.** Every Concerto grid bin (1 m × 30 min) with both binned SUNA nitrate and σ₀ (n = 35,513).
2. **Fit.** nitrate = N_ref·exp(b·(σ₀ − σ_ref)) with σ_ref = 26 kg m⁻³ (`SIG_REF`), by nonlinear least squares (`scipy.optimize.curve_fit`, started from a log-linear fit). This is the same curve as MATLAB `fit(x, y, 'exp1')` (a·exp(b·σ₀) with a = N_ref·exp(−b·σ_ref)); writing it around σ_ref makes N_ref the nitrate at σ₀ = 26 instead of an extrapolation to σ₀ = 0.
   Current data: N_ref = 8.41 µmol L⁻¹ (95% CI 8.38–8.43), b = 1.259 m³ kg⁻¹ (95% CI 1.255–1.263; nitrate increases ×3.5 per 1 kg m⁻³), R² = 0.988, RMSE = 1.12 µmol L⁻¹.
3. **Synthetic field.** `nitrate_synthetic` = N_ref·exp(b·(σ₀ − σ_ref)) at every grid bin with σ₀, over the full Concerto record. Gaps in σ₀ stay as gaps.
4. **Combined field.** `nitrate_combined` is the measured nitrate where a bin has SUNA data and the synthetic nitrate elsewhere.
5. **Check.** Where both exist, synthetic − measured has R² = 0.99, RMSE = 1.12 µmol L⁻¹ and bias = −0.06 µmol L⁻¹. The notebook maps the difference in depth and time.

The synthetic field assumes the nitrate–σ₀ relationship from 5–8 Oct holds for the rest of the record; it does not include changes in nitrate on an isopycnal (e.g. uptake, remineralisation, or a different water mass). The fit coefficients (`fit_N_ref`, `fit_sigma0_ref`, `fit_b`) and statistics are stored as attributes of `nitrate_synthetic` in the merged file.

## `data/`

| File | Contents |
|---|---|
| `Odara_NOPPAmazon_RBR_L3_grid1m_30min.nc` | Wirewalker RBR Concerto CTD + optics, **Level 3**, generated with **PyWirewalker**. Gridded at 1 m × 30 min (depth 0.5–499.5 m; 2026-10-05 15:15 to 2026-10-12 12:15 UTC). Variables include temperature, salinity, σ₀, dissolved O₂, PAR, three irradiance channels, backscatter (700 nm), chlorophyll-a fluorescence, FDOM, N² and `n_casts` (0 = bin filled by interpolation). Time is in ms since 1970-01-01 UTC. Used by the chl notebook. |
| `Odara_INSTRUMENT_L2_upcast_grid0.5m.nc` | Wirewalker RBR CTD + optics, **Level 2 upcast grid**, generated with **PyWirewalker**. 0.5 m bins (0.25–499.75 m) × 451 upcasts. `time` is 2-D (depth × cast), the mean sample time in each bin. Used by the SUNA notebook to put pressure, T, S and σ₀ on the SUNA samples. |
| `CalCastShallow_down_binned.csv` | Ship CTD **calibration cast 1**, downcast, 1 m bins (4–338 m). 2026-10-05 17:01–17:11 UTC at 5.94°N, 47.45°W. Sea-Bird variables: dual T/C, salinity, O₂, PAR, C-Star transmissometer, fluorometers (`flECO-AFL`, `flC`, `flSP`), plus TEOS-10 SA, CT and `sigma0`. `timeQ` is seconds since 2000-01-01. Bottles from this cast are used for both calibrations. |
| `CalCastShallow2_Cast6_down_binned.csv` | Ship CTD **calibration cast 2**, downcast, 1 m bins (3.5–397 m). 2026-10-12 ~14:23 UTC at 4.96°N, 44.46°W. Same variables as cast 1. Checked in the chl notebook, not used. |
| `locations_1793300481324.csv` | xeos GPS fixes from the Wirewalker surface buoy: 2,028 fixes from 2026-10-02 to 2026-10-12, including the transit before deployment. Columns: `Timestamp` (UTC), `Latitude`, `Longitude` (device and modem fields removed). |
| `MOD_Amazon_Nutrients_Oct_2026.xlsx` | Bottle nutrients (NO₃, PO₄, SiO₄, NO₂, NH₄; µmol L⁻¹), analysis run 261026CR1. Duplicate samples (R1, R2) from cast 1 (5, 12, 44, 120, 175, 340 m) and cast 2 (10, 30, 65, 85, 120, 330 m), named `castN-DDDm-RN`. Several samples are noted "Loose cap". Contact and billing details from the lab report removed. |
| `SNA2623A.CAL` | SUNA V2 SN 2623 calibration file (cal A, created 2026-05-12). It holds extinction coefficients for nitrate (`NO3`) and seawater (`SWA`, `TSWA`) and the reference spectrum, 191.9–394.1 nm. Calibrated at T_CAL = 20 °C with CONC_CAL_SWA = 35.05. |
| `SUNA_CSV/` | SUNA nitrate frames exported with SharedNitrate 1.0.0 (one file per `.BIN`, `C0000001`–`C0000063`; 104,012 frames, 2026-10-04 20:13 to 2026-10-12 18:36 UTC). Columns include `Original NO3` (µM and mg N L⁻¹, the instrument's own value), `Processed NO3`, fitted SWA/TSWA, baseline terms, RMSe and absorbance at 254 and 350 nm. |
| `SUNA_CSV_ABS/` | SUNA absorbance spectra (SATNABS frames) for the same files: `Post-Processed Nitrate` and absorbance at 30 wavelengths, 217.06–239.99 nm (103,998 frames). These are the input to the TSP correction. |

## Environment

The environment is managed with [pixi](https://pixi.sh) and pinned in `pixi.toml` + `pixi.lock` (conda-forge; Windows, macOS on Intel and Apple Silicon, and Linux).

```bash
pixi install          # create the environment from the lockfile
pixi run lab          # open the notebooks in Jupyter Lab
pixi run all          # run all three notebooks in order
pixi run chl          # chl notebook only
pixi run suna         # SUNA notebook only
pixi run merge        # chl + SUNA, then the merge notebook
```

`pixi run chl`, `suna`, `merge` and `all` write executed copies of the notebooks, with figures, to `executed/` (not tracked). The L3 netCDF files they write go to `data/` and are not tracked either.
`pixi task list` shows every task.

## Usage

1. `BASE` in each notebook's configuration cell is `'data/'`, relative to the notebook, so nothing needs editing after cloning.
2. `pixi run lab` and run all cells, or `pixi run all`. Figures and summary tables print inline.
3. Set `WRITE_OUTPUT = False` in a notebook to run it without writing netCDF files (the merge notebook then has no inputs).

## Notes

*[insert notes here]*

## References

- Zheng, B., et al. (2023), PNAS. Wirewalker SUNA processing; see the SI.
- Zheng, B., et al. (2024). TSP correction of SUNA nitrate (`calc_Bofu_NO3.m`).
- Zhang, X., Hu, L., and He, M.-X. (2009), Scattering by pure seawater: effect of salinity, *Optics Express*, 17(7), 5698–5710.
- Sullivan, J. M., and Twardowski, M. S. (2009), Angular shape of the oceanic particulate volume scattering function in the backward direction, *Applied Optics*, 48, 6811.
- Feen, M. L. (2020), Chlorophyll fluorescence corrections from a rapid-profiling, autonomous Wirewalker, M.S. thesis, University of Rhode Island.
