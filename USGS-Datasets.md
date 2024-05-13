The United States Geological Survey (USGS) provides a wide range of water data, including flows, reservoirs, lakes, and groundwater data. The USGS water data is accessible through various services, such as Instant Value Service, Daily Value Service, and Site Service. These services allow users to retrieve recent and historical values for streamflow and other time-series parameters, daily statistical data, and information about hydrologic sites.


## USGS Water Data Sets

Flow: https://waterdata.usgs.gov/co/nwis/current/?type=flow&group_key=huc_cd

Reservoirs & Lakes: https://waterdata.usgs.gov/co/nwis/current/?type=res&group_key=huc_cd

Groundwater Current: https://waterdata.usgs.gov/co/nwis/current/?type=gw

Groundwater Historical: https://waterdata.usgs.gov/co/nwis/uv/?referred_module=gw

## USGS API services

### [Site Service Documentation:](https://waterservices.usgs.gov/rest/Site-Service.html)
- use this service to retrieve information about the millions of hydrologic sites


### [Instantaneous Values (IV) Dataset](https://waterdata.usgs.gov/nwis/iv)
- Provides real-time water data.
- Includes streamflow, water quality, and groundwater levels.
- Data typically recorded at 15-60 minute intervals.
- Useful for real-time monitoring and flood forecasting.

### [Daily Values (DV) Dataset](https://waterdata.usgs.gov/nwis/dv)
- Do not use this for getting historical min and max flow! This only has mean flow
- Offers daily summaries of water data.
- Aggregates information on streamflow, water quality, etc., on a daily basis.
- Essential for understanding daily water condition fluctuations and trends.

### [Daily Values (DV) Statistics Dataset](https://waterdata.usgs.gov/nwis/dvstat)
- Contains long-term statistical summaries based on DV data.
- Provides statistics such as mean, median, max, and min daily values.
- Includes percentile flows for each day.
- Valuable for hydrological analysis, resource management, and historical condition assessment.

## National Map
- [watershed boundary ArcGIS service](https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer)
  - [HU6](https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer/3)
  - can be used to lookup watersheds via a rest API
- [3DHP](https://hydro.nationalmap.gov/arcgis/rest/services/3DHP_all/MapServer)
  - could it be used to look up reservoirs or other river confluences upstream?

## USGS GitHUB

[River DL](https://github.com/USGS-R/river-dl)
- intent of this repository was to predict stream temperature and streamflow