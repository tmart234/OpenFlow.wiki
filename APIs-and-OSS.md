# APIs, Hydrologic Forcing Sources & OSS

Beyond USGS, Colorado DWR, NOAA/NWS, USDA NRCS, and USBR, OpenFlow draws on several zero-auth academic/public APIs (plus opt-in NASA Earthdata sources) for weather, radiation/ET, soil moisture, sub-daily rain intensity, elevation-band snow, drought, and static catchment attributes.

---

## 1. gridMET (University of Idaho — Default Point Weather, Energy & Basin Rain)

- **Endpoint:** `https://thredds.northwestknowledge.net/thredds/ncss/agg_met_{var}_1979_CurrentYear_CONUS.nc`
- **Module:** `openFlowML/data/get_basin_precip.py`
- **Coverage & Resolution:** 4-km daily CONUS grids, 1979–present (~2-day reporting lag, bridged by NWS Stage IV and gauge forecasts at live inference).
- **Used for:**
  - **Default gauge-collocated point weather** (`weather_source = "gridmet"`): `tmmn` / `tmmx` (converted to tenths of °C) and `pr` (mm), replacing nearby GHCND stations to avoid elevation bias.
  - **Travel-time basin zone rain/snow** (`rain_{local,mid,far}`, `snow_{local,mid,far}`) averaged over NLDI contributing-area polygons.
  - **Radiation & evaporative energy balance** (`srad` MJ/m²/day, `pet` reference ET mm/day, `vpd` kPa).

---

## 2. Open-Meteo Suite (Zero-Auth Weather, ERA5-Land, Ensemble & Forecast Archive)

Open-Meteo provides zero-auth JSON endpoints used across both training and live inference:

| API | Endpoint | Module(s) | Purpose |
|---|---|---|---|
| **Forecast API** | `https://api.open-meteo.com/v1/forecast` | `get_forecast.py`, `get_hydro_forcing.py`, `get_gridded_swe.py` | 14-day daily weather (`TMIN`, `TMAX`, `precipitation`), radiation/PET/VPD energy, 7-day hourly rain intensity, and trailing GFS analysis bridge for ERA5-Land soil moisture & snow depth |
| **Ensemble API** | `https://ensemble-api.open-meteo.com/v1/ensemble` | `get_forecast.py` | Multi-member weather ensemble spread (`precip_ens_std`, `precip_ens_p90`, `temp_ens_std`) at live inference |
| **ERA5-Land Archive API** | `https://archive-api.open-meteo.com/v1/archive` (`models=era5_seamless`) | `get_hydro_forcing.py`, `get_gridded_swe.py` | Continuous 1950–present volumetric soil moisture (`sm_surface`, `sm_rootzone`), hourly precipitation collapsed to convective intensity (`precip_max1h`, `precip_max3h`, `precip_wet_hours`), and elevation-band gridded SWE (`snow_depth × 250 mm/m`) |
| **Elevation API** | `https://api.open-meteo.com/v1/elevation` | `get_gridded_swe.py` | Partitions each basin's sample points into low / mid / high elevation tertiles |
| **Previous Runs API** | `https://previous-runs-api.open-meteo.com/v1/forecast` | `get_gefs_reforecast.py`, `live_forcing.py` | Archived GFS forecasts (`2024+`, lead days 1–7) for real-forecast decoder training and live-forcing verification |

---

## 3. EPA StreamCat API (Static Physical Catchment Attributes — Phase 5)

- **Endpoint:** `https://api.epa.gov/StreamCat/streams/metrics`
- **Module:** `openFlowML/data/build_station_attributes.py` → checked into `openFlowML/data/station_attributes.json` (80 Mountain West gauges; zero runtime API calls during training or inference).
- Keyed by NHDPlusV2 COMID (resolved via USGS NLDI) to supply **18 static watershed attributes**: drainage area, mean/catchment elevation & relief, climate normals (precip, temperature, water balance, runoff), baseflow index (`bfi_pct`), soil permeability/clay/sand, bedrock depth, forest/shrub cover, topographic wetness index, dam storage, and ungauged fraction.

---

## 4. US Drought Monitor (USDM)

- **Endpoint:** `https://usdmdataservices.unl.edu/api/HUCStatistics/GetDSCI`
- **Module:** `openFlowML/data/get_drought.py`
- Weekly HUC8 **Drought Severity and Coverage Index (DSCI)** on a `0..500` scale (`sum(D{c}_pct * weight_c)` for `D0..D4`), forward-filled to daily (`drought_index`). Zero auth.

---

## 5. NASA Earthdata (Opt-In — Requires `EARTHDATA_USERNAME` / `EARTHDATA_PASSWORD`)

Both NASA datasets are fetched via `earthaccess` + `h5py` and are **opt-in** so local CLIs, CI defaults, and mobile workflows never require credentials:

- **SMAP L3 Enhanced Soil Moisture (`SPL3SMP_E` v006):** `openFlowML/data/nasa_moisture.py` — 9-km passive radiometer soil moisture averaged over HUC8 polygons (2015–present; bounded 1 GB LRU disk cache). Disabled by default in CI (`OPENFLOW_DISABLE_SMAP=1`) because ERA5-Land already covers all 25 years with zero auth; enable via workflow input `enable_smap=true`.
- **NLDAS-2 Forcing & Noah Land Surface Model (`NLDAS_FORA0125_H`, `NLDAS_NOAH0125_H` v2.0):** `openFlowML/data/get_hydro_forcing.py` — 1/8° CONUS radar-disaggregated hourly precipitation and 4-layer Noah soil moisture (1979–present). Select via `OPENFLOW_HYDRO_SOURCE=nldas` (workflow input `hydro_source: nldas`).

---

## 6. Key Open-Source Libraries & Hydrology References

### Core Python & Mobile Export Stack
- **TensorFlow / Keras (`2.13`)** — Seq2Seq residual LSTM training and canonical `.h5` export (pinned via `openFlowML/constraints-train.txt`)
- **`coremltools`** — Unrolled CoreML `mlprogram` (`.mlpackage`) export for iOS 15+
- **TFLite** — Builtins-only float32 & parity-gated int8 export for Android
- **`pandas`, `numpy`, `scipy`, `h5py`, `pyarrow`, `shapely`, `matplotlib`, `scikit-learn`** — Data pipeline, Parquet feature store, NetCDF/HDF5 readers, polygon zone building, and hydrograph charts

### Hydrology ML Benchmarks & Tools
- **[NeuralHydrology](https://github.com/neuralhydrology/neuralhydrology)** — Reference regional hydro-LSTM framework (Kratzert et al. 2019, 2024; Klotz et al. 2022)
- **Google Flood Forecasting** — Operational hindcast/forecast LSTM & data assimilation (Nearing et al. 2022, *HESS*; Nearing et al. 2024, *Nature*)
- **[FCPG Tools](https://fcpgtools.readthedocs.io/en/latest/cookbook.html)** — Pre-computed grids of upstream basin characteristics
- **[AIStream-Peelout / flow-forecast](https://github.com/AIStream-Peelout/flow-forecast)** — Open-source time-series forecasting library for river flows
- **[USGS River DL](https://github.com/USGS-R/river-dl)** — Deep learning for stream temperature and discharge
