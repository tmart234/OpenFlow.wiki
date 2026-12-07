# National Weather Service (NWS)

The National Weather Service (NWS, an agency within NOAA) supplies OpenFlow's 7-day basin-zone precipitation & temperature forecasts, operational river forecasts via NWPS, and near-real-time Stage IV precipitation analyses.

---

## 1. NWS Gridpoint Weather Forecasts (`api.weather.gov`)

Used by `openFlowML/data/build_basin_zones.py` and `openFlowML/data/get_basin_precip.py` to build 7-day forecast rain and snow averaged over each river's travel-time zones (`local`, `mid`, `far`, and `ungauged`):

1. **Resolve point to WFO grid cell** (run once during `build_basin_zones.py` and stored in `basin_zones.json`):
   ```
   GET https://api.weather.gov/points/{latitude},{longitude}
   ```
2. **Fetch gridded forecast** (at inference / daily forecast time, with a descriptive `User-Agent` header):
   ```
   GET https://api.weather.gov/gridpoints/{WFO}/{gridX},{gridY}
   ```
   - Extracts 6-hourly `quantitativePrecipitation` (mm, spread evenly across its hours) and hourly `temperature` (°C).
   - Aggregates to local calendar days, splits rain vs. snow via `liquid_fraction = clip((T + 1) / 4, 0, 1)`, and takes area-weighted means over each zone's sample points.
   - Because NWS gridpoint forecasts extend ~7 days, `basin_precip_known` is `1` for decoder days `0..6` and `0` beyond day 7. (14-day point temperature/precip/energy forecasts come from Open-Meteo — see [APIs & OSS](APIs-and-OSS).)

- [NWS Web API Documentation](https://www.weather.gov/documentation/services-web-api)
- [forecast.weather.gov](https://forecast.weather.gov/)

---

## 2. Forecasted River Data — NWPS (Successor to AHPS)

NWS replaced the legacy Advanced Hydrologic Prediction Service (AHPS) with the **National Water Prediction Service (NWPS)** API (`https://api.water.noaa.gov/nwps/v1/docs/`):

```
GET https://api.water.noaa.gov/nwps/v1/gauges/{LID}/stageflow
GET https://api.water.noaa.gov/nwps/v1/reaches/{reachId}/streamflow?series=medium_range_blend
```

- `openFlowML/data/nwps.py` queries `/gauges/{LID}/stageflow` for ~30 days of observed stage/flow and the current deterministic River Forecast Center (RFC) forecast (e.g., CBRFC in the Upper Colorado, WGRFC for the Rio Grande in New Mexico).
- `openFlowML/data/get_cbrfc.py` uses NWPS as primary (with legacy `water.weather.gov/ahps2/hydrograph_to_xml.php` XML only as a fallback).
- `openFlowML/data/get_nwm_prior.py` queries `/reaches/{reachId}/streamflow?series=medium_range_blend` for 10-day NOAA National Water Model v3 guidance.
- Note that some gauges (like Royal Gorge `CNCC2`) have no official NWS RFC forecast, and others (like Lower Taos Box `TJBN5`) only receive WGRFC forecasts during flood events.

See [NOAA Data Sets](NOAA-Data-Sets) for full NWPS payload details and unit conversions.

---

## 3. Stage IV Daily Multi-Sensor Precipitation

- **Base URL:** `https://water.noaa.gov/resources/downloads/precip/stageIV/`
- **File:** `nws_precip_1day_YYYYMMDD_conus.nc` (24 h ending 12Z on `YYYYMMDD`, mapped to the prior local day).
- Used by `openFlowML/data/get_basin_precip.py` (with `h5py`) to fill the trailing 1–2 days after gridMET ends.
