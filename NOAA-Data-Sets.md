### NOAA Datasets

#### Colorado River Basin Forecast Center (CBRFC)

The Colorado River Basin Forecast Center (CBRFC) is a dataset provided by the National Oceanic and Atmospheric Administration (NOAA). It contains valuable information and forecasts related to the Colorado River Basin, which is a significant water resource in the southwestern United States.

The CBRFC dataset includes the following information:
- Streamflow forecasts
- Precipitation data
- Snow water equivalent data
- Reservoir levels and inflows
- Evapotranspiration estimates
- Soil moisture conditions

The data is collected from various sources, including weather stations, stream gauges, and satellite imagery. It is used to support water management decisions, flood forecasting, and drought monitoring in the Colorado River Basin.

## API Endpoints

The CBRFC dataset can be accessed through the following API endpoints:

### Streamflow Forecasts

```
GET https://www.cbrfc.noaa.gov/ws/forecast/streamflow
```

- Description: Provides streamflow forecasts for various locations in the Colorado River Basin.
- Parameters:
  - `location`: The identifier of the location for which the forecast is requested.
  - `startDate`: The start date of the forecast period (YYYY-MM-DD).
  - `endDate`: The end date of the forecast period (YYYY-MM-DD).

### Precipitation Data

```
GET https://www.cbrfc.noaa.gov/ws/data/precipitation
```

- Description: Provides historical and real-time precipitation data for the Colorado River Basin.
- Parameters:
  - `location`: The identifier of the location for which the precipitation data is requested.
  - `startDate`: The start date of the data period (YYYY-MM-DD).
  - `endDate`: The end date of the data period (YYYY-MM-DD).

### Snow Water Equivalent Data

```
GET https://www.cbrfc.noaa.gov/ws/data/swe
```

- Description: Provides snow water equivalent data for various locations in the Colorado River Basin.
- Parameters:
  - `location`: The identifier of the location for which the snow water equivalent data is requested.
  - `date`: The date for which the data is requested (YYYY-MM-DD).

### Reservoir Levels and Inflows

```
GET https://www.cbrfc.noaa.gov/ws/data/reservoir
```

- Description: Provides reservoir level and inflow data for major reservoirs in the Colorado River Basin.
- Parameters:
  - `reservoir`: The identifier of the reservoir for which the data is requested.
  - `startDate`: The start date of the data period (YYYY-MM-DD).
  - `endDate`: The end date of the data period (YYYY-MM-DD).

## Additional Resources
- [Colorado Basin River Forecast Center](https://www.cbrfc.noaa.gov/)
- [NOAA National Weather Service - Colorado Basin River Forecast Center](https://www.weather.gov/cbrfc/)

#### GHCND (Global Historical Climatology Network - Daily):
- **Description**: A comprehensive dataset with daily weather observations from global land-based stations.
- **Variables**: Precipitation, snowfall, snow depth, and extreme temperatures.
- **Uses**: Climate monitoring, weather forecasting, and research.
- **Data Frequency**: Daily observations.
- **Core Values**:
  - `PRCP`: Precipitation
  - `SNOW`: Snowfall
  - `SNWD`: Snow depth
  - `TMAX`: Maximum temperature
  - `TMIN`: Minimum temperature
- **Access**: [GHCND Readme](https://www1.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt)

#### GHCNM (Global Historical Climatology Network - Monthly):
- **Description**: Monthly climate summaries from global land-based stations.
- **Variables**: Mean, max, and min temperature, total precipitation.
- **Uses**: Climate trend analysis and climate change studies.
- **Data Frequency**: Monthly summaries.

#### GSOD (Global Surface Summary of the Day):
- **Description**: Daily summary from the Integrated Surface Dataset (ISD).
- **Variables**: Temperature, dew point, pressure, wind, visibility, precipitation.
- **Uses**: Aviation, weather forecasting, and climate research.
- **Data Frequency**: Daily summaries.

#### Global Summary of the Month (GSOM) v1:
- **Description**: Monthly weather summaries providing aggregated data on key weather variables.

#### Global Summary of the Year (GSOY) v2:
- **Description**: Annual weather summaries offering a broad overview of yearly weather patterns.

#### Integrated Surface Dataset (Global):
- **Description**: A global collection combining surface weather observations from stations and ships.
- **Variables**: Includes a wide range of weather parameters.
- **Uses**: Comprehensive climate analysis and historical weather studies.
