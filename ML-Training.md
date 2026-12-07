# ML Dataset & Training

OpenFlow trains a multi-station, probabilistic **sequence-to-sequence residual LSTM ensemble** in GitHub Actions (CPU) on **25 years** of multi-source hydrologic data. Every passing training run on `dev`/`main` is verified against persistence and flood-peak gates before automatic release to mobile and forecast workflows.

![OpenFlow Architecture](https://raw.githubusercontent.com/tmart234/OpenFlow/dev/assets/OpenFlowML_diagram.svg)

```mermaid
flowchart LR
    ENC_IN["encoder_input<br/>(60d x 42 feats)"] --> ENC["Encoder LSTM (64u)"]
    CTX["station_input (StationDropout)<br/>+ basin_input (+ opt. static_input MLP)"] --> ENC
    CTX --> DEC["Decoder LSTM (64u)"]
    PERS["persistence_input<br/>(last day Min/Max)"] --> DEC
    DEC_IN["decoder_input<br/>(14d x 32 forecast feats)"] --> DEC
    ENC -- "state (h, c)" --> DEC
    DEC --> DELTA["Delta Head"]
    DEC_IN --> SKIP["Linear Skip +<br/>StationUpstreamGain"]
    DELTA --> ADD["Add (+ persistence)"]
    SKIP --> ADD
    PERS --> ADD
    ADD --> PT["persistence_plus_delta<br/>(1, 14, 2)"]
    DEC -- "StopGradient" --> QB["QuantileBand<br/>(conformal + rise cal)"]
    ADD --> QB
    QB --> FQ["flow_quantiles<br/>(1, 14, 2, 5)"]
```

---

## Stations & Training History

### Core production stations (`.github/site_ids.txt`, 8 stations)
| Site ID | Station / Reach | Upstream Gauges (`upstream_gauges.json`) | Known Upstream Days (`K`) |
|---|---|---|---|
| `USGS:09163500` | Colorado River near CO–UT State Line (Westwater) | Cameo (`USGS:09095500`) + Gunnison nr GJ (`USGS:09152500`) | 6 |
| `USGS:09114500` | Gunnison River near Gunnison | Taylor (`USGS:09110000`) + East (`USGS:09112500`) at Almont | 5 |
| `USGS:09070500` | Colorado River near Dotsero | Kremmling (`USGS:09058000`) + Eagle (`USGS:09070000`) | 6 |
| `DWR:ARKCANCO` | Arkansas River at Cañon City (Royal Gorge) | Wellsville (`DWR:ARKWELCO`) | 1 |
| `USGS:08276500` | Rio Grande below Taos Junction Bridge (Lower Taos Box) | Alamosa + Conejos → Lobatos daily anchor (`DWR:RIOLOBCO`) | 7 |
| `DWR:CONMOGCO` | Conejos River near Mogote | None (NWS RFC + ML) | 0 |
| `USGS:09180000` | Dolores River near Cisco (Gateway–Dewey) | Bedrock (`USGS:09171100`) + San Miguel at Uravan (`USGS:09177000`) | 6 |
| `USGS:06719505` | Clear Creek at Golden | Clear Creek near Lawson (`USGS:06716500`) | 0 |

### Regional scaling option (Phase 5)
`.github/site_ids_regional.txt` expands training to **80 vetted Mountain West gauges** across CO, WY, NM, UT, ID, and MT (curated by `openFlowML/data/curate_regional_sites.py`: ≥15 years of ≥90% complete daily flow, 25–50,000 km² drainage area). Pair with `use_static_attributes=true`, `specific_discharge=true`, `lstm_units=128`–`256`, and `station_dropout=0.3` for cross-basin and zero-shot transfer.

### 25-year Incremental Feature Store (`openFlowML/data/feature_store.py`)
Fetching 25 years of APIs from scratch on every training run takes >1.5 hours. Instead:
- Each station's pre-normalized daily merged DataFrame is cached as Parquet (`.csv.gz` fallback) under `OPENFLOW_CACHE_DIR`.
- Subsequent runs only backfill older years or refresh the trailing **14 days** (catching USGS provisional revisions and gridMET's ~2-day lag).
- Cache invalidation is automatic whenever `upstream_gauges.json`, `basin_zones.json`, weather/hydro source, or `OPENFLOW_DISABLE_*` flags change.
- **Sync Dataset Cache** (`.github/workflows/sync_dataset.yml`) runs every Sunday at 22:00 UTC (2 h before training) and updates the `dataset-cache` GitHub Release (including cached archived weather forecasts from `get_gefs_reforecast.py`).

---

## Features & No-Leakage Windowing

`openFlowML/windowing.py` builds per-station, gap-aware sliding windows with two strict invariants:
1. **No cross-station windows** and **no pooled-mean gap fill** — core flow/temperature gaps ≤7 days are interpolated time-aware per station; longer gaps drop affected windows cleanly.
2. **Zero flow leakage in the decoder** — the **60-day encoder** sees past observations; the **14-day decoder** sees **only** features available at forecast time.

### Encoder inputs (42 features × 60 days)
| Group | Columns | Source & Notes |
|---|---|---|
| Observed flow | `Min Flow`, `Max Flow` | USGS IV (true daily min/max) or CO DWR `surfacewatertsday` (drops `-999`) |
| Point weather | `TMIN`, `TMAX`, `precipitation` | Gauge-collocated 4-km gridMET (default, tenths of °C & mm); legacy NOAA GHCND fallback |
| Point SNOTEL SWE | `SWE` | NRCS AWDB REST API v1 (HUC8 mean) |
| Elevation-band SWE | `swe_low`, `swe_mid`, `swe_high`, `delta_swe_mid`, `delta_swe_high`, `gridded_swe_observed` | Open-Meteo Elevation + ERA5-Land (`era5_seamless`) + GFS tail bridge across basin tertiles |
| Continuous soil moisture | `sm_surface`, `sm_rootzone`, `hydro_sm_observed` | ERA5-Land (`era5_seamless`) + GFS bridge (default) or NASA NLDAS-2 Noah (`hydro_source=nldas`) |
| Opt-in SMAP soil moisture | `soil_moisture`, `sm_observed` | NASA SMAP L3 Enhanced (`SPL3SMP_E` v006); disabled by default in CI (`OPENFLOW_DISABLE_SMAP=1`) |
| Sub-daily rain intensity | `precip_max1h`, `precip_max3h`, `precip_wet_hours`, `precip_intensity_observed` | ERA5-Land (or NLDAS-2) hourly precipitation collapsed to daily convective metrics |
| Energy balance | `srad`, `pet`, `vpd`, `energy_observed` | gridMET daily shortwave radiation (MJ/m²/day), reference ET (mm/day), VPD (kPa) |
| Basin travel-time rain/snow | `rain_local`, `rain_mid`, `rain_far`, `snow_local`, `snow_mid`, `snow_far`, `basin_precip_observed` | NLDI contributing area split into `<100`, `100–250`, `>250` river-km zones (gridMET + Stage IV) |
| Upstream gauges | `upstream_flow`, `upstream_observed` | Lag-shifted weighted sum of upstream gauges (or Lobatos diversion anchor for Taos Box) |
| Drought & reservoirs | `drought_index`, `reservoir_storage`, `reservoir_release`, `reservoir_observed` | USDM HUC8 DSCI (`0..500`); USBR RISE (`.github/reservoir_mapping.txt`, currently commented out) |
| Operational streamflow prior | `prior_flow`, `prior_observed` | NWS RFC + NOAA NWM v3 retrospective/operational reach flow (`get_nwm_prior.py`) |
| Seasonality | `doy_sin`, `doy_cos` | Leap-year-aware cyclic day of year |

### Decoder inputs (32 features × 14 days)
| Group | Columns | Horizon / Availability Rule |
|---|---|---|
| Point weather forecast | `TMIN`, `TMAX`, `precipitation` | 14 days (Open-Meteo GFS; real archived forecasts injected in training when cached) |
| Upstream inflow | `upstream_flow`, `upstream_known`, `upstream_change` | Known for `d < K = min(lag_days) + forecast_days`, held past `K`; `upstream_change` uses `mass_balance_hold` |
| Basin zone rain/snow | `rain_{local,mid,far}`, `snow_{local,mid,far}`, `basin_precip_known` | Known for 7 days (NWS gridpoint QPF); 0 in scaled space after |
| Energy balance forecast | `srad`, `pet`, `vpd`, `energy_known` | 14 days (Open-Meteo extended forecast) |
| Sub-daily rain intensity | `precip_max1h`, `precip_max3h`, `precip_wet_hours`, `precip_intensity_known` | 7 days (Open-Meteo hourly forecast) |
| Forecast provenance & spread | `precip_ens_std`, `precip_ens_p90`, `temp_ens_std`, `ens_spread_known`, `forcing_is_forecast`, `lead_day_norm` | Ensemble uncertainty from GEFS/Open-Meteo Ensemble; `forcing_is_forecast=1` on real/live forecasts, `0` on observed-weather windows |
| Operational prior | `prior_flow`, `prior_known`, `prior_change` | Known up to 10 days (NWS RFC extended by NOAA NWM v3 medium-range blend) |
| Seasonality | `doy_sin`, `doy_cos` | 14 days |

### Optional static catchment attributes (`static_input`, 18 features)
When `OPENFLOW_STATIC_ATTRIBUTES=1`, a 6th tensor passes 18 z-scored EPA StreamCat physical attributes (`openFlowML/data/station_attributes.json`): `log_area_km2`, `elev_mean_m`, `elev_cat_m`, `elev_relief_m`, `precip_mean_mm`, `tmean_c`, `water_balance`, `runoff_mean_mm`, `bfi_pct`, `soil_perm`, `clay_pct`, `sand_pct`, `rock_depth_cm`, `forest_pct`, `shrub_pct`, `wetness_index`, `log_dam_storage`, `ungauged_frac`.

### Scaling & specific discharge
- Heavy-tailed flow and precipitation columns (`Min Flow`, `Max Flow`, `precipitation`, `upstream_flow`, `rain_*`, `snow_*`, `precip_max1h`, `precip_max3h`, `prior_flow`) are `log1p`-transformed then z-scored (`scalers.json`).
- Scalers are fit **strictly on training-period rows** before windowing (leak-free).
- Indicator columns (`*_observed`, `*_known`, `forcing_is_forecast`) and `lead_day_norm` are never z-scored.
- With `OPENFLOW_SPECIFIC_DISCHARGE=1` (Phase 5 opt-in), flow columns are divided by `area_km2 / 2.446575545` into `mm/day` before `log1p` + z-score, and inverted back to cfs at evaluation/inference.

---

## Model Architecture (`openFlowML/model.py`)

| Component | Production Spec | Rationale |
|---|---|---|
| **Backbone** | 1-layer Encoder LSTM (64 units, `tanh`/`sigmoid`) → state handoff `[h, c]` → 1-layer Decoder LSTM (64 units) | Matches operational hindcast/forecast hydro-LSTMs (Kratzert et al. 2019; Nearing et al. 2024); 128-unit & 180-day variants tested worse on 8 basins (`docs/MODEL_DESIGN.md`) |
| **Embeddings & fallback** | `station_embedding` (8-d) + `basin_embedding` (8-d) broadcast to every encoder/decoder step; `StationDropout(rate=0.1)` randomly zeroes `station_input` during training | Trains index `0` as a genuine generic-station vector for unseen stations; `mask_zero=True` was removed because it had no effect past `RepeatVector` and hindered TFLite conversion |
| **Optional static MLP** | 2-layer `tanh` MLP (`32 → 16`) on `static_input`, concatenated into context + attribute-gated base upstream gain | Enables physically conditioned zero-shot transfer to ungauged/unseen stations |
| **Residual persistence anchor** | `persistence_plus_delta = persistence_input + delta` | Persistence ("no change") is the zero-output baseline, not a competitor |
| **Linear + per-river upstream skip** | Zero-init `TimeDistributed(Dense)` linear skip on decoder inputs + `StationUpstreamGain` embedding on `upstream_change` | Lets rivers where upstream gauges carry ~100% of flow vs a fraction learn separate direct gains instead of fighting over one coefficient |
| **Probabilistic range (`QuantileBand`)** | Outputs `[0.05, 0.25, 0.50, 0.75, 0.95]` quantiles (`flow_quantiles`); 0.50 slot = point forecast behind `StopGradient`; non-negative gaps trained with `PinballLoss` | Non-crossing quantiles that cannot degrade the point forecast; calibrated via split-conformal scaling per lead day, per station (`band_station_calibration`), and selectively widened on predicted rising limbs (`band_rise_calibration`) |
| **Loss & weighting** | Huber (`δ = 0.05`) on point forecast + Pinball loss on quantiles; sample weights `event_weight = 2.0` and `lead_weight_power = 1.0` | Median-seeking loss matching reported median absolute % error while emphasizing flood rises, recessions, and short leads |
| **Optimization** | Adam (`lr = 1e-3`, `clipnorm = 1.0`), `batch_size = 64`, `dropout = 0.2`, `epochs = 50`, `ReduceLROnPlateau` (`patience = 3`), `EarlyStopping` (`patience = 6`) | Stable training with zero exploding-gradient regressions |
| **Ensemble & final refit** | 3 independently seeded networks averaged into one Keras graph (`model.average_ensemble`); after held-out evaluation, retrained on all windows (`final_refit = true`) | Reduces single-seed noise while ensuring deployed models learn from the newest ~2 years of floods |

---

## Verification, Cross-Validation & Quality Gate

### Chronological split & embargo
Windows are split chronologically per station with an embargo gap ≥ `decoder_days` (14 days) so no forecast target overlaps across train/validation/test boundaries.

### Quality gate (`openFlowML/evaluate.py`, `release_check.py`)
Every `Weekly ML Training` run writes `quality_report.json` / `.md` and **blocks release** if any gate fails:
1. Day-1 error within `1.1×` of persistence.
2. Beats persistence from day 3 onward.
3. Rising-flow median peak ratio ≥ `0.80`.
4. Rising-flow median peak timing error ≤ `1.0` day.
5. Worst-lead-day 90% forecast-range coverage ≥ `75%`.

### Latest published benchmark (`model-2026.12.07` / `model-225`)
Trained on 25 years across all 8 core stations (10,648 held-out test windows; perfect forcing hindcast, daily max flow median absolute % error vs persistence):

| Scope | Day 1 | Day 3 | Day 5 | Day 7 | Day 14 | Rise Peak Ratio |
|---|---|---|---|---|---|---|
| **All 8 stations** | **2.6%** / 4.0% | **4.5%** / 9.0% | **5.5%** / 12.2% | **6.8%** / 14.8% | **11.9%** / 20.6% | **0.84** |
| Lower Taos Box | 2.4% / 3.4% | 3.4% / 7.3% | 3.8% / 10.4% | 4.2% / 11.7% | 9.3% / 16.9% | 0.86 |
| Colorado River (State Line) | 1.8% / 3.4% | 2.7% / 7.5% | 3.0% / 10.5% | 4.5% / 12.8% | 8.3% / 16.8% | 0.88 |
| Colorado River (Dotsero) | 1.9% / 2.9% | 2.6% / 6.5% | 3.0% / 8.6% | 4.4% / 10.3% | 10.4% / 14.0% | 0.96 |
| Gunnison River (Gunnison) | 2.0% / 3.5% | 3.1% / 7.1% | 4.0% / 8.9% | 5.5% / 11.2% | 8.9% / 16.9% | 0.96 |
| Royal Gorge | 2.0% / 3.5% | 5.7% / 7.3% | 7.2% / 9.6% | 8.8% / 11.6% | 12.4% / 16.2% | 0.79 |
| Clear Creek | 4.6% / 5.5% | 7.8% / 10.8% | 8.9% / 13.8% | 10.5% / 16.9% | 12.8% / 24.9% | 0.79 |
| Dolores River (Gateway–Dewey) | 4.3% / 7.2% | 6.9% / 18.3% | 8.4% / 25.8% | 10.1% / 30.4% | 21.6% / 40.4% | 0.81 |
| Conejos River | 4.3% / 6.1% | 8.7% / 13.5% | 11.3% / 19.4% | 13.1% / 23.9% | 16.7% / 31.6% | 0.79 |

- **90% range coverage:** 88–91% across days 1–14 (50% range: 47–54%); **75%** of rising 7-day peaks inside the 90% range.
- **Real-forecast gap (`live_forcing.py`):** enable `OPENFLOW_LIVE_FORCING=1` (workflow input `live_forcing`) to additionally score held-out windows using archived GFS forecasts from Open-Meteo Previous Runs.

### Cross-validation (`openFlowML/crossval.py`, **Cross-validate Model** workflow)
- **Leave-water-years-out (`--mode water-year`, default):** splits all water years into `--folds 5` contiguous blocks so every snow season is held out once (~33k+ windows instead of ~2 test years).
- **Leave-basin-out (`--mode leave-basin-out`):** holds out entire basins/stations to benchmark zero-shot transfer with `station_input = 0` and EPA StreamCat `static_input`.
- Compare two runs locally with `python openFlowML/crossval.py --compare run_a/cv_report.json run_b/cv_report.json`.

---

## Running Training & Ablations

Training triggers automatically every **Monday at 00:00 UTC** on `dev`, on any push to a `train/**` branch, or manually via **Actions → Weekly ML Training**:

| Env Var / Workflow Input | Default | Purpose |
|---|---|---|
| `OPENFLOW_TRAINING_YEARS` / `training_years` | `25` | Years of history per station |
| `OPENFLOW_SITE_IDS_FILE` / `site_ids_file` | `.github/site_ids.txt` | Switch to `.github/site_ids_regional.txt` for 80-station regional runs |
| `OPENFLOW_HYDRO_SOURCE` / `hydro_source` | `era5` | Continuous SM & hourly rain source (`era5` or `nldas`) |
| `OPENFLOW_DISABLE_SMAP` / `enable_smap` | Disabled (`false`) | Opt in to NASA SMAP L3 HDF5 (requires Earthdata secrets) |
| `OPENFLOW_TRAIN_REAL_FORECASTS` / `train_real_forecasts` | `1` (`true`) | Inject cached archived weather forecasts into decoder training |
| `OPENFLOW_STATIC_ATTRIBUTES` / `use_static_attributes` | `0` (`false`) | Enable 18-feature EPA StreamCat `static_input` MLP |
| `OPENFLOW_SPECIFIC_DISCHARGE` / `specific_discharge` | `0` (`false`) | Area-normalize flow as `mm/day` before `log1p` |
| `OPENFLOW_LSTM_UNITS` / `lstm_units` | `64` | LSTM hidden width (`128`–`256` recommended for 80+ rivers) |
| `OPENFLOW_STATION_DROPOUT` / `station_dropout` | `0.1` | `StationDropout` rate (`0.3` recommended for regional zero-shot transfer) |
| `OPENFLOW_DISABLE_{UPSTREAM,BASIN_PRECIP,ENERGY,HYDRO_FORCING,GRIDDED_SWE,PRIOR,DROUGHT,RESERVOIR}` | Unset | Feature-group ablation switches |