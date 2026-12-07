# Welcome to the OpenFlow Wiki

OpenFlow is an automated MLOps and hydrologic river-flow forecasting system for Mountain West rivers. It powers on-device forecasts in [OpenFlowMobile](https://github.com/tmart234/OpenFlowMobile) and produces daily operational hydrographs and verification archives in GitHub Actions.

Contact `tmart234@gmail.com` or open an issue on [tmart234/OpenFlow](https://github.com/tmart234/OpenFlow) to contribute.

## System Overview

![OpenFlow Architecture](https://raw.githubusercontent.com/tmart234/OpenFlow/dev/assets/OpenFlowML_diagram.svg)

OpenFlow combines two complementary forecasting engines across **8 core production gauges** (scalable to **80 vetted Mountain West gauges**):

- **Hourly upstream routing** (`openFlowML/routing.py`, `flow_forecast.py`) — tracks observed upstream flood waves using kinematic flow-dependent travel times, diversion anchoring, gauged tributaries, ungauged basin rain, and NWS RFC upstream forecasts (strongest over hours **0–36**).
- **14-day probabilistic Seq2Seq LSTM** (`openFlowML/model.py`, `train.py`) — a 60-day encoder → 14-day decoder residual ensemble trained on 25 years of multi-source forcing, emitting daily min/max flow (`persistence_plus_delta`) and split-conformal calibrated 5–95% quantiles (`flow_quantiles`) (strongest over days **2–14**).
- **Routing + ML Fusion** (`openFlowML/fusion.py`) — blends hourly routing/NWS and daily ML in `log1p`-flow space with lead-dependent weights and mixture-variance uncertainty bands.
- **Mobile Releases & Daily Feature Feed** (`export_mobile.py`, `feature_feed.py`) — ships verified CoreML + TFLite model bundles as `model-YYYY.MM.DD` GitHub Releases alongside ~22 KB daily pre-assembled input tensors on the `forecast-archive` branch for 100% on-device parity with zero mobile API credentials.

## Wiki Pages

### Architecture, ML & Operations
- **[ML Dataset & Training](ML-Training)** — Feature store, 42 encoder / 32 decoder features, Seq2Seq residual LSTM architecture, quantile calibration, cross-validation, quality gate, and regional scaling.
- **[Routing, Forecast CLI & Fusion](Routing-and-Fusion)** — Hourly kinematic routing, Lobatos/Cerro anchors, `flow_forecast.py` CLI, Routing–ML lead-weighted fusion, crest backtesting, and daily forecast archive scoring.
- **[Mobile Deployments (iOS & Android)](ML-iOS-Deployments)** — CoreML and TFLite export, `manifest.json` verification, `Release Model` automation, and the Daily Mobile Feature Feed.

### Data Sources & APIs
- **[USGS Datasets](USGS-Datasets)** — NWIS Instantaneous/Daily Values, Site Service, NLDI upstream basin delineation & COMID resolution, and National Map WBD.
- **[Colorado DWR](Colorado-Division-of-Water-Resources-(DWR))** — CO DWR daily surface-water and hourly telemetry REST APIs, timezone/sentinel handling, and registered stations.
- **[NOAA Data Sets](NOAA-Data-Sets)** — NWPS Gauge & Reach APIs, CBRFC forecasts, National Water Model v3 (operational & retrospective), GEFS v12 reforecasts, Stage IV precipitation, and legacy GHCND.
- **[National Weather Service (NWS)](National-Weather-Service-(NWS))** — NWS gridpoint QPF/temperature forecasts (`api.weather.gov`), NWPS (replacing legacy AHPS), and Stage IV precipitation analysis.
- **[USDA (NRCS / SNOTEL)](United-States-Department-of-Agriculture-(USDA))** — NRCS AWDB REST API v1 for HUC8 SNOTEL SWE, Watershed Boundary Dataset HU levels, and elevation-band gridded SWE complement.
- **[USBR (Reclamation)](USBR)** — USBR RISE reservoir storage/release API, Round 3 experiment findings, and Snow-to-Flow (S2F) seasonal baselines.
- **[APIs, Forcing Sources & OSS](APIs-and-OSS)** — gridMET, Open-Meteo (Forecast, Ensemble, ERA5-Land Archive, Elevation, Previous Runs), EPA StreamCat, US Drought Monitor (USDM), opt-in NASA Earthdata (SMAP & NLDAS-2), and hydrology references.

## Repository Technical Specs

Detailed versioned contracts live alongside the code in `docs/`:
- [`docs/INFERENCE.md`](https://github.com/tmart234/OpenFlow/blob/dev/docs/INFERENCE.md) — Exact input/output tensor contract, scaling/inversion formulas, CoreML/TFLite notes, and Daily Mobile Feature Feed specification.
- [`docs/MODEL_DESIGN.md`](https://github.com/tmart234/OpenFlow/blob/dev/docs/MODEL_DESIGN.md) — Design rationale, hyperparameter & input ablations, and quantile calibration experiments.
- [`docs/VERIFICATION.md`](https://github.com/tmart234/OpenFlow/blob/dev/docs/VERIFICATION.md) — ML quality reports, live-forcing gap, 2015–present routing crest backtest results, and per-river guidance.
