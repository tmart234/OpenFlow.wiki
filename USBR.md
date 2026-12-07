# USBR — U.S. Bureau of Reclamation

The U.S. Bureau of Reclamation (USBR) manages major western reservoirs and dams (such as Blue Mesa, Crystal, McPhee, Platoro, Ruedi, Taylor Park, Twin Lakes, and Turquoise Lake) and publishes both historical reservoir observations via **RISE** and seasonal water-supply forecasts via **Snow-to-Flow (S2F)**.

---

## RISE API (`openFlowML/data/get_reservoir.py`)

- **Portal:** [USBR RISE](https://data.usbr.gov/rise/)
- **Result endpoint:** `https://data.usbr.gov/rise/api/result`
- **Catalog lookup:** `https://data.usbr.gov/rise/api/catalog-item?query=<reservoir name>`

`get_reservoir.py` reads station-to-reservoir mappings from `.github/reservoir_mapping.txt` (`<site_id>, <reservoir_name>, <storage_itemId>, <release_itemId>`) and pulls daily storage (acre-feet) and release (cfs) to populate `reservoir_storage`, `reservoir_release`, and `reservoir_observed`. Stations with no active mapping default cleanly to `0` (`reservoir_observed = 0`).

### Round 3 Experiment Finding (Why `.github/reservoir_mapping.txt` Is Currently Commented Out)
In Round 3 testing (see [`docs/MODEL_DESIGN.md`](https://github.com/tmart234/OpenFlow/blob/dev/docs/MODEL_DESIGN.md)), verified RISE daily storage and release series for **Platoro, McPhee, Crystal, Blue Mesa, Ruedi, Taylor Park, Twin Lakes, and Turquoise Lake** were enabled and tested on held-out windows. Enabling historical reservoir states **worsened** error (8.80% vs. 8.60% across two seeds; Conejos day-7 error 15.7% vs. 14.9%): the model gains little from *past* reservoir states when downstream gauges already reflect past releases, while the decisive variable — **planned future release schedules** — is not published in RISE.

The verified item IDs remain documented (commented out) in `.github/reservoir_mapping.txt` for future ablations, while operational scheduled releases are instead captured through **NWS RFC + NOAA NWM v3 streamflow priors** (`openFlowML/data/get_nwm_prior.py`).

---

## Snow-to-Flow (S2F) Seasonal Baseline (`openFlowML/data/get_s2f.py`)

Reclamation publishes monthly seasonal water-supply runoff volume forecasts (typically April–July or April–September) used by water managers across the Upper Colorado and Pacific Northwest basins:
- [USGS / USBR Snow-to-Flow Visualization](https://labs.waterdata.usgs.gov/visualizations/snow-to-flow/index.html#/)
- [Upper Colorado Water Supply Forecasts](https://www.usbr.gov/uc/water/crsp/wsf/)
- [USBR Upper Colorado STF Navigator](https://www.usbr.gov/uc/water/hydrodata/stf/) & [STF Site Map](https://www.usbr.gov/uc/water/hydrodata/stf/site_map.html)
- [USBR Pacific Northwest Hydromet Forecasts](https://www.usbr.gov/pn/hydromet/forecast.html)

## Additional USBR Resources
- [Upper Colorado Historical Reservoir Data](https://www.usbr.gov/rsvrWater/HistoricalApp.html)
- [Great Plains / Colorado Lakes & Reservoirs](https://www.usbr.gov/gp/lakes_reservoirs/colorado_lakes.html)
- [USBR PyForecast](https://github.com/usbr/PyForecast) — monthly/seasonal inflow forecasting toolkit
