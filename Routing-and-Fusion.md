# Routing, Forecast CLI & Fusion

Alongside the 14-day daily ML model, OpenFlow includes an **hourly upstream-routing forecaster** (`openFlowML/routing.py`, `flow_forecast.py`) and a **lead-weighted Routing–ML fusion engine** (`openFlowML/fusion.py`). Routing needs no trained model to run and excels at crest timing on hours **0–36**, while the ML model excels over days **2–14**.

---

## Forecast CLI (`openFlowML/flow_forecast.py`)

Run locally with no trained model (hourly routing or NWS official forecast) or add `--model-dir` to overlay the trained ML ensemble and blended fusion curve:

```bash
# Hourly routing / NWS forecast only
python openFlowML/flow_forecast.py --site taos-box --days 7 --out-dir forecast_out

# With trained ML model overlay + Routing–ML fused curve
python openFlowML/flow_forecast.py --site westwater --days 7 \
  --model-dir model_release --out-dir forecast_out
```

### Supported CLI aliases (`openFlowML/data/upstream_gauges.json`)
| River / Reach | Site ID | Aliases | Forecast Mode |
|---|---|---|---|
| Lower Taos Box (Rio Grande) | `USGS:08276500` | `taos-box`, `lower-taos-box`, `taos`, `TJBN5` | Hourly routing (Cerro + Red River + Rio Pueblo de Taos; Lobatos → Alamosa/Mogote continuation) |
| Royal Gorge (Arkansas River) | `DWR:ARKCANCO` | `royal-gorge`, `royal`, `arkansas-royal-gorge`, `CNCC2` | Hourly routing from Wellsville (`WSVC2`) + ungauged rain |
| Conejos River near Mogote | `DWR:CONMOGCO` | `conejos`, `conejos-river`, `mogote`, `MOGC2` | NWS RFC forecast (`MOGC2`) → recession + ML |
| Dolores River (Gateway–Dewey) | `USGS:09180000` | `dolores`, `dolores-gateway`, `gateway-dewey`, `dolores-cisco`, `DOLU1` | Hourly routing from Bedrock + San Miguel at Uravan + NWS RFC comparison |
| Colorado River (State Line / Westwater) | `USGS:09163500` | `westwater`, `state-line`, `ruby-horsethief`, `colorado-state-line`, `CCUC2` | Hourly routing from Cameo + Gunnison near GJ + NWS RFC comparison |
| Clear Creek at Golden | `USGS:06719505` | `clear-creek`, `clear-creek-golden`, `golden`, `GLDC2` | Hourly routing from Clear Creek near Lawson (`IDOC2`) |
| Colorado River near Dotsero | `USGS:09070500` | `EGLC2` | Hourly routing from Kremmling + Eagle below Gypsum |
| Gunnison River near Gunnison | `USGS:09114500` | `GUSC2` | Hourly routing from Taylor + East at Almont |

Outputs per site: `<slug>_forecast.csv`, `<slug>_forecast.json`, and `<slug>_forecast.png` (showing observed flow, routing/NWS hydrograph, ML 90% range, fused curve, peak callout, and verified backtest skill footnote).

---

## How Hourly Upstream Routing Works (`openFlowML/routing.py`)

1. **28-day rolling calibration:** Fits per-reach travel time (`lag_hours`, 2-h steps), linear-reservoir attenuation (`k_hours`, capped at 12 h), and recency-weighted gain/intercept on the trailing ~4 weeks of live observations so seasonal gains/losses track current conditions.
2. **Diversion-capacity anchor (San Luis Valley → Lobatos → Taos Box):** Irrigation ditches divert most small rises from April–October, while large flood pulses exceed ditch capacity (`divert_capacity_cfs = 500`, `flood_pass_through = 0.5`). Observations anchor at Lobatos (`LOBC2`), then continue into the forecast using Alamosa (`ALAC2`) + Conejos (`MOGC2`) observations and RFC forecasts passed through the diversion rule.
3. **Kinematic wave flow-dependent travel time (Cerro → Taos Junction Bridge):** For Lower Taos Box hourly routing, OpenFlow anchors one gauge closer at **Rio Grande near Cerro (`USGS:08263500` / `CERN5`)**, which crests a median 11 h ahead of Taos Junction Bridge (4–7 h in large floods). Travel time scales with flow via `lag(q) = lag_ref * (q / q_ref)^(-exponent)` (`routing.variable_shift`), plus mass-balance tributary additions from **Rio Pueblo de Taos** (2 h lag) and **Red River** (5 h lag).
4. **Ungauged basin rain flux:** Daily observed gridMET + NWS Stage IV rain and NWS gridpoint QPF over each river's ungauged contributing area (`basin_zones.json`) feed a calibrated local-runoff response.
5. **Bias decay & recession:** Current gauge offset decays over 24 h; beyond the upstream + RFC horizon, mainstem and tributary flows follow split recession curves.

---

## Lead-Weighted Routing–ML Fusion (`openFlowML/fusion.py`)

When `--model-dir` is supplied, `fusion.blend_forecasts()` combines hourly routing/NWS (`routing_ef`) and daily ML (`ml_daily`) in `log1p`-flow space:

- Smooth exponential routing weight anchored at `now` (`w(0) = 1`): `w(h) = exp(-h / tau)`
- Adaptive timescale `tau` (`choose_tau_hours`):
  - `routing`: `max(18, min_lag_hours + 12) + (18 h if RFC present)`
  - `nws`: `48 h`
  - `recession`: `12 h`
- Predictive uncertainty bands are combined via the **mixture law of total variance** in log space, so disagreement between routing and ML widens the uncertainty band naturally instead of hiding it.

---

## Verification & Daily Forecast Archive

Full numbers and per-river guidance live in [`docs/VERIFICATION.md`](https://github.com/tmart234/OpenFlow/blob/dev/docs/VERIFICATION.md).

### Routing Crest Backtest (`openFlowML/crest_backtest.py`)
Runs on routing PRs, monthly, and on demand (**Routing Crest Backtest** workflow) across every sharp flood crest since 2015 at 12 h, 24 h, and 48 h lead times:
- **Royal Gorge (35 crests):** median timing error 7 / 7 / 7.5 h; crest ratio 0.75–0.82.
- **Dolores, Gateway–Dewey (60 crests):** median timing error 6 / 8.5 / 8 h; crest ratio 0.86–0.91.
- **Lower Taos Box (54 crests):** median timing error 5.5 / 13 / 25 h (4 h on floods ≥1,000 cfs at 12 h lead); crest ratio 0.88–0.98.
- CI gates fail any river whose median timing error fails to beat "it crests now" or whose crest ratio leaves `0.7–1.3`.

### Daily Forecast Archive (`forecast-archive` branch, `openFlowML/score_archive.py`)
Because NWS does not archive past deterministic river forecasts, the daily **Flow Forecast** workflow (13:17 UTC) commits every day's routing, NWS official, ML, and fused forecasts (`archive/YYYY-MM-DD/*.json`, `*.csv`) — plus the Daily Mobile Feature Feed (`feed/`) — to the `forecast-archive` branch and scores the trailing 60 days side by side against observed flows in the workflow summary.
