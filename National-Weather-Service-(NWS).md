NWS is an agency within NOAA

# Forecasted Weather Data
[forecast.weather.gov](https://forecast.weather.gov/) is a website provided by the National Weather Service that offers forecasted weather data for locations across the United States. To retrieve weather data for a specific location, you can use the site's URL structure, which accepts latitude and longitude coordinates.
For example, to get the forecast for a location with latitude 37.7749 and longitude -122.4194, you can use the following URL:
https://forecast.weather.gov/MapClick.php?lat=37.7749&lon=-122.4194

The NWS also provides a Web Service API that allows developers to retrieve weather data programmatically. The API endpoint for getting the forecast data is:
[https://api.weather.gov/points/{latitude},{longitude}](https://api.weather.gov/points/%7Blatitude%7D,%7Blongitude%7D)
You can find more information about the NWS API and its usage in the [API documentation](https://www.weather.gov/documentation/services-web-api).

# Forecasted River Data
You can find river forecast data through the NWS Advanced Hydrologic Prediction Service (AHPS). The AHPS provides river forecasts, flood warnings, and other hydrologic information for various locations across the United States.
To access river forecast data programmatically, you can use the NWS River Forecast API. The API endpoint for retrieving river forecast data is:
[https://api.weather.gov/ahps/forecasts/{office_id}/{river_name}](https://api.weather.gov/ahps/forecasts/%7Boffice_id%7D/%7Briver_name%7D)
Replace {office_id} with the NWS office ID and {river_name} with the name of the river for which you want to retrieve the forecast data. You can find more information about the River Forecast API and its usage in the [API documentation](https://www.weather.gov/documentation/services-web-api#/default/get_ahps_forecasts__office_id___river_name_).
