# USGS Datasets

The United States Geological Survey (USGS) supplies real-time and historical streamflow observations, gauge metadata, upstream watershed network delineation (NLDI), and Watershed Boundary Dataset (WBD) polygons for OpenFlow.

## How OpenFlow Uses USGS Services

| Service | Endpoint | OpenFlow Module(s) | Purpose |
|---|---|---|---|
| **NWIS Instantaneous Values (IV)** | `https://nwis.waterservices.usgs.gov/nwis/iv/` | `openFlowML/data/get_flow.py`, `crest_backtest.py` | 15-minute discharge (`00060`) aggregated to **true daily Min Flow and Max Flow** (cfs) and hourly routing series |
| **NWIS Daily Values (DV)** | `https://nwis.waterservices.usgs.gov/nwis/dv/` | `openFlowML/data/get_flow.py`, `get_upstream.py`, `curate_regional_sites.py` | Daily mean discharge (`00060`, `stat_cd=00003`) for upstream gauge routing and regional gauge vetting |
| **NWIS Site Service** | `https://waterservices.usgs.gov/nwis/site/` | `openFlowML/data/utils/get_coordinates.py`, `curate_regional_sites.py` | Gauge coordinates, metadata, and Mountain West regional gauge discovery (CO, WY, NM, UT, ID, MT) |
| **USGS NLDI (Network Linked Data Index)** | `https://api.water.usgs.gov/nldi/linked-data/nwissite/USGS-{id}` | `openFlowML/data/build_basin_zones.py`, `get_nwm_prior.py`, `build_station_attributes.py` | Upstream HUC12 contributing-area delineation (excluding closed basins) and NHDPlusV2 COMID / NWM `reachId` resolution |
| **The National Map WBD ArcGIS REST** | `https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer` | `openFlowML/data/get_swe.py`, `utils/get_watershed.py`, `utils/get_poly.py`, `build_basin_zones.py` | HUC2–HUC12 lookup and polygon retrieval (HU6 layer 3, HU8 layer 4, HU12 layer 6) |

## API Notes

### [Instantaneous Values (IV) Service](https://waterservices.usgs.gov/docs/instantaneous-values/instantaneous-values-details/)
- Provides real-time and historical 15–60 minute streamflow (`parameterCd=00060`).
- **Why OpenFlow uses IV for target stations:** USGS Daily Values (DV) only publish daily *mean* flow, not diurnal min/max peaks (which swing dramatically during snowmelt and summer storms). `get_flow.py` fetches IV in multi-year chunks in RDB format and computes true daily min/max.

### [Daily Values (DV) Service](https://waterservices.usgs.gov/docs/daily-values/daily-values-details/)
- Provides daily mean discharge (`statCd=00003`).
- Used by `get_upstream.py` (`get_daily_mean_flow`) for upstream gauge history and by `curate_regional_sites.py` to vet ≥15-year continuous records across the Mountain West.

### [Site Service](https://waterservices.usgs.gov/docs/site-service/site-service-details/)
- Used to look up station latitude/longitude (`get_coordinates.py`) and query active stream gauges (`siteType=ST`) by state.

### [NLDI & NHDPlusV2](https://waterdata.usgs.gov/blog/nldi-intro/)
- Given a USGS site ID, NLDI navigates the upstream stream network (`navigation/UT/huc12pp`) to return exact contributing HUC12s without accidentally including closed basins (like the San Luis Valley Closed Basin inside HUC4 1301) or downstream portions of the gauge's own HUC8.
- Also resolves each gauge to its NHDPlusV2 `comid` (= NOAA National Water Model `reachId`), used by both `get_nwm_prior.py` and `build_station_attributes.py` (EPA StreamCat).

### The National Map — Watershed Boundary Dataset (WBD)
- [WBD MapServer](https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer) — REST query endpoint for HU2–HU12 boundaries.
- [3D Hydrography Program (3DHP)](https://hydro.nationalmap.gov/arcgis/rest/services/3DHP_all/MapServer) — Next-generation hydrography network reference.

## Web Portals & Related Repos
- [Colorado Current Streamflow](https://waterdata.usgs.gov/co/nwis/current/?type=flow&group_key=huc_cd)
- [Colorado Reservoirs & Lakes](https://waterdata.usgs.gov/co/nwis/current/?type=res&group_key=huc_cd)
- [USGS River DL (`USGS-R/river-dl`)](https://github.com/USGS-R/river-dl) — Deep-learning framework for stream temperature and streamflow prediction.