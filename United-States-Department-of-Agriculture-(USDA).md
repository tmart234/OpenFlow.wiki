# USDA — Natural Resources Conservation Service (NRCS)

The [National Water and Climate Center (NWCC)](https://www.wcc.nrcs.usda.gov/), part of the USDA Natural Resources Conservation Service (NRCS), operates the **SNOTEL** mountain snowpack network and maintains the **Air and Water Database (AWDB)** REST API used by OpenFlow.

## AWDB REST API v1 (`openFlowML/data/get_swe.py`)

OpenFlow fetches daily Snow Water Equivalent (`WTEQ`, inches → mm or direct HUC8 mean) from the public AWDB REST API v1 (no authentication required):

- **Swagger / Docs:** [AWDB REST API Swagger UI](https://wcc.sc.egov.usda.gov/awdbRestApi/swagger-ui.html)
- **Station lookup by HUC8:**
  ```
  GET https://wcc.sc.egov.usda.gov/awdbRestApi/services/v1/stations
  ```
  `get_swe.py` resolves each gauge's enclosing HUC8 via the USGS National Map WBD ArcGIS service, then queries active `SNTL` stations in that HUC8.
- **Daily SWE time series:**
  ```
  GET https://wcc.sc.egov.usda.gov/awdbRestApi/services/v1/data
  ```
  Requests element `WTEQ` across the station triplets and averages them into the daily `SWE` encoder feature (interpolated across interior gaps up to 30 days since snowpack varies slowly).

### Elevation-Band Gridded SWE Complement (`openFlowML/data/get_gridded_swe.py`)
Single-HUC8 SNOTEL averages leave gaps where a gauge's own HUC8 has few or zero SNOTEL sites (for example, Royal Gorge has 0 SNOTEL sites in its HUC8, and Clear Creek and Colorado State Line have only 1) and miss retreating snowlines across elevation bands. To complement SNOTEL, OpenFlow also computes **elevation-band gridded SWE** (`swe_low`, `swe_mid`, `swe_high`, `delta_swe_mid`, `delta_swe_high`) across low/mid/high elevation tertiles of each basin's NLDI contributing area using Open-Meteo Elevation + ERA5-Land (`era5_seamless`) + GFS tail bridge.

---

## Watershed Boundary Dataset (WBD)

[NRCS WBD Product Description](https://datagateway.nrcs.usda.gov/Catalog/ProductDescription/WBD.html) — standard hydrologic unit hierarchy used across OpenFlow (queried via the USGS National Map WBD ArcGIS service):

- **HU2** — Region (e.g. `14` Upper Colorado)
- **HU4** — Subregion (e.g. `1401` Colorado Headwaters)
- **HU6** — Basin
- **HU8** — Sub-Basin (used for `basin_embedding`, SNOTEL `SWE`, USDM `drought_index`, and optional SMAP)
- **HU12** — Sub-Watershed (used by `build_basin_zones.py` via USGS NLDI to delineate exact upstream contributing areas while excluding closed basins)

## Additional NRCS Products
- [Colorado SWE Percentage Map](https://www.wcc.nrcs.usda.gov/ftpref/support/states/CO/products/#state=co&element=wteq)
- [Report Generator](https://wcc.sc.egov.usda.gov/reportGenerator/) — interactive CSV builder for SNOTEL & snow-course reports.
