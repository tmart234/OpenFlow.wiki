# NOAA Data Sets

NOAA provides OpenFlow's operational river observations and forecasts (NWPS / CBRFC), continental streamflow model guidance (National Water Model v3), archived numerical weather reforecasts (GEFS v12), radar/gauge precipitation analyses (Stage IV), and legacy weather station observations (NCEI GHCND).

---

## National Water Prediction Service (NWPS) API

[water.noaa.gov](https://water.noaa.gov/) and the **[NWPS REST API](https://api.water.noaa.gov/nwps/v1/docs/)** are the primary NOAA hydrologic endpoints used across OpenFlow (replacing the retired AHPS web services).

### 1. Gauge Metadata & Stage/Flow (`openFlowML/data/nwps.py`, `find_lid.py`, `get_cbrfc.py`)
```
GET https://api.water.noaa.gov/nwps/v1/gauges/{LID}
GET https://api.water.noaa.gov/nwps/v1/gauges/{LID}/stageflow
```
- Returns ~30 days of 15-min/hourly observed stage & flow plus the current deterministic **River Forecast Center (RFC)** forecast (`issuedTime` + forecast series).
- **Important payload details:** `primary` is stage (ft), `secondary` is flow (usually in **`kcfs`** — multiply by 1,000 using `secondaryUnits`), and missing values are encoded as `-999`. `nwps.py` normalizes both into plain cfs with `NaN` for missing.
- Also returns `reachId` (NHDPlusV2 COMID) and `usgsId` for cross-linking to NWM and NLDI.
- Run `python openFlowML/data/find_lid.py --site-id <SITE_ID>` to find nearby NWS 5-letter LIDs via `GET https://api.water.noaa.gov/nwps/v1/gauges`.

### 2. National Water Model v3 Reach Forecasts (`openFlowML/data/get_nwm_prior.py`)
```
GET https://api.water.noaa.gov/nwps/v1/reaches/{reachId}/streamflow?series=medium_range_blend
```
- Zero-auth 10-day medium-range blended ensemble streamflow forecast for any NHDPlusV2 river reach in CONUS.
- OpenFlow combines official NWS RFC forecasts (which incorporate scheduled dam releases) with NWM v3 medium-range blend out to 10 days (`prior_flow` / `prior_change`), bias-aligned onto the gauge's observed scale over overlap days.

---

## Colorado Basin River Forecast Center (CBRFC)

The [CBRFC](https://www.cbrfc.noaa.gov/) ([NWS CBRFC portal](https://www.weather.gov/cbrfc/)) issues operational 5-day deterministic river forecasts across the Upper Colorado Basin, incorporating scheduled reservoir releases (e.g., McPhee, Aspinall/Blue Mesa, Platoro).

OpenFlow accesses CBRFC forecasts programmatically through the **NWPS stageflow API** (`nwps.py` / `get_cbrfc.py`) for upstream gauges (`ALAC2`, `MOGC2`, `DBDC2`, `SMUC2`, `KRMC2`, `GPSC2`, `ALTC2`, `ALEC2`, `CAMC2`, `GJNC2`) and target gauges (`DOLU1`, `CCUC2`, `EGLC2`, `GUSC2`, `MOGC2`). Because NOAA/NWS does not archive past deterministic RFC forecasts, OpenFlow's daily **Flow Forecast** workflow archives them to the `forecast-archive` branch for side-by-side verification (`score_archive.py`).

---

## AWS Open Data Hydrologic & Weather Archives (Zero Auth)

### NOAA National Water Model v3.0 Retrospective (`get_nwm_prior.py`)
- **Store:** `s3://noaa-nwm-retrospective-3-0-pds/CONUS/zarr/chrtout.zarr`
- Multi-decade historical daily reach streamflow keyed by NWM `reachId` (COMID); optionally read when `xarray` + `zarr` + `s3fs` are installed (degrades cleanly to `prior_observed = 0` otherwise).

### NOAA GEFS v12 Reforecast (`openFlowML/data/get_gefs_reforecast.py`)
- **Base URL:** `https://noaa-gefs-retrospective.s3.amazonaws.com/GEFSv12/reforecast/`
- Covers **2000–2019** (5 daily members `c00` + `p01`..`p04`, 3-hourly out to 10–16 days).
- Supports HTTP Range reads via `.idx` inventories for surface `APCP`, `TMAX`, `TMIN`, and `DSWRF` (when `cfgrib`/`eccodes` are installed) to train the ML decoder on real archived forecast errors alongside Open-Meteo Previous Runs (`2024+`).

---

## NWS Stage IV Precipitation Analysis (`openFlowML/data/get_basin_precip.py`)
- **URL pattern:** `https://water.noaa.gov/resources/downloads/precip/stageIV/YYYY/MM/DD/nws_precip_1day_YYYYMMDD_conus.nc`
- Multi-sensor radar + gauge 24-hour CONUS precipitation ending 12Z (requires `h5py`).
- Used at live inference and in `flow_forecast.py` to bridge gridMET's ~2-day reporting lag over each basin's travel-time zones (`local`, `mid`, `far`, `ungauged`).

---

## NCEI GHCND — Legacy Point Weather (`openFlowML/data/get_noaa.py`)

- **Endpoints:** `https://www.ncei.noaa.gov/access/services/data/v1`, `https://www.ncei.noaa.gov/pub/data/ghcn/daily/ghcnd-stations.txt`
- **Variables:** `TMAX`, `TMIN` (tenths of °C), `PRCP` (tenths of mm, converted to mm in `combine_data.py`).
- **Status in OpenFlow:** Superseded as the default point weather source by **gauge-collocated 4-km gridMET** (`weather_source = "gridmet"`), which eliminates elevation offsets between river gauges and nearby weather stations. Legacy `"noaa"` mode remains supported for older releases and ablations.
- [NCEI Data Service API Docs](https://www.ncei.noaa.gov/support/access-data-service-api-user-documentation) | [GHCND Readme](https://www1.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt)
