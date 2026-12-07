# Colorado Division of Water Resources (DWR)

*Our favorite state-operated dataset <3*

Colorado DWR (CDSS) provides fast, reliable, zero-auth daily and hourly streamflow REST APIs covering year-round Colorado state gauges — including stations like Royal Gorge (`ARKCANCO`) and Conejos (`CONMOGCO`) that are critical for OpenFlow.

## Endpoints Used by OpenFlow

| Endpoint | OpenFlow Module(s) | Purpose |
|---|---|---|
| `https://dwr.state.co.us/Rest/GET/api/v2/surfacewater/surfacewatertsday/` | `openFlowML/data/get_CODWR_flow.py` | Historical daily discharge (min, max, mean cfs) for training and upstream daily history |
| `https://dwr.state.co.us/Rest/GET/api/v2/telemetrystations/telemetrytimeserieshour/` | `openFlowML/crest_backtest.py`, `flow_forecast.py` | Hourly telemetry discharge for routing backtests and live routing calibration |
| `https://dwr.state.co.us/Rest/GET/api/v2/surfacewater/surfacewaterstations/` | `openFlowML/data/utils/get_coordinates.py`, `build_basin_zones.py` | Station coordinates, HUC metadata, and USGS cross-references |

## Implementation Gotchas (Fixed in OpenFlow)

- **Missing-value sentinel (`-999`):** DWR daily records occasionally emit `-999` for missing discharge. `get_CODWR_flow.py` explicitly drops negative/sentinel readings before merging.
- **Local clock timestamps (MST/MDT):** DWR hourly telemetry timestamps are reported in local `America/Denver` clock time (observing daylight saving time), not fixed MST. `crest_backtest.py` and `routing.py` localize as `America/Denver` to eliminate the 1-hour seasonal timing offset.
- **Scale splicing with NWPS:** At some shared gauges (notably Lobatos `DWR:RIOLOBCO` / `LOBC2`), DWR daily archive values can differ systematically from USGS-based NWPS readings. `ml_inference.splice_on_training_scale` prioritizes the DWR training archive and scales any trailing NWPS/RFC continuation by the median 14-day overlap ratio.

## Registered CO DWR Stations in OpenFlow

- **Target stations:** `DWR:ARKCANCO` (Arkansas River at Cañon City / Royal Gorge, year-round), `DWR:CONMOGCO` (Conejos River near Mogote)
- **Upstream / anchor gauges:** `DWR:ARKWELCO` (Arkansas River near Wellsville → Royal Gorge), `DWR:RIOALACO` (Rio Grande at Alamosa → Taos Box), `DWR:RIOLOBCO` (Rio Grande near Lobatos → Taos Box daily anchor)

## Links
- [CO DWR Station Viewer (example: ARKCANCO)](https://dwr.state.co.us/Tools/Stations/ARKCANCO?params=DISCHRG)
- [CDSS REST API Help](https://dwr.state.co.us/rest/get/help)
- [Surface Water Stations Query Generator](https://dwr.state.co.us/Rest/GET/Help/SurfaceWaterStationsGenerator)
