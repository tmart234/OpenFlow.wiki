The United States Bureau of Reclamation (USBR) manages water resources in the western United States, including reservoirs and dams. The USBR provides historical and current data for reservoirs, as well as an API called RISE for accessing information about reservoirs, such as coordinates, location tags, and basin information. The RISE API can also be used to fetch historical data.
- https://www.usbr.gov/rsvrWater/HistoricalApp.html
- https://www.usbr.gov/gp/lakes_reservoirs/colorado_lakes.html

## [Snow to Flow](https://labs.waterdata.usgs.gov/visualizations/snow-to-flow/index.html#/)
- [STF Site Map](https://www.usbr.gov/uc/water/hydrodata/stf/site_map.html)
- [STF Navigator](https://www.usbr.gov/uc/water/hydrodata/stf/)
- [STF NWCC Station Plots](https://nwcc-apps.sc.egov.usda.gov/awdb/stf-plots/UT/Colorado%20R%20nr%20Cisco.html)# USBR

## [RISE API](https://data.usbr.gov/rise/api)
- Use to get reservoirs/dam level readings
    - URL ex: https://data.usbr.gov/rise/api/result/downloadall?query[]=itemId.383.before.2023-05-01.after.2023-04-24.order.ASC&type=json&filename=RISE%20Time%20Series%20Query%20Package%20(2023-05-01)&order=ASC

## [pyForecast](https://github.com/usbr/PyForecast)
 - useful in predicting monthly and seasonal inflows and streamflows
 - "In this project, we use a combination of APIs and services provided by NOAA, USGS, and USBR to fetch, analyze, and visualize temperature, water flow, and reservoir data. The collected data is then stored in CSV files for further processing and analysis."
