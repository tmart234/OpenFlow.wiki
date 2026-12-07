# Mobile Deployments (iOS CoreML & Android TFLite)

OpenFlow trains and ships a single multi-river ensemble model that runs **100% on-device** on iOS (CoreML) and Android (TFLite), paired with a lightweight **Daily Mobile Feature Feed** so mobile clients ([OpenFlowMobile](https://github.com/tmart234/OpenFlowMobile)) achieve exact parity with server-side Python inference without bundling API credentials or re-implementing 10+ hydrological scrapers.

For the complete byte-level tensor contract, see [`docs/INFERENCE.md`](https://github.com/tmart234/OpenFlow/blob/dev/docs/INFERENCE.md).

---

## End-to-End Release Pipeline

```mermaid
flowchart LR
    TR["Weekly ML Training<br/>(ml_training.yml)"] --> QG["Quality Gate<br/>(evaluate.py --gate)"]
    QG --> EXP["Mobile Export<br/>(export_mobile.py)"]
    EXP --> REL["Release Model<br/>(release_model.yml + release_check.py)"]
    REL --> GHR["GitHub Release<br/>model-YYYY.MM.DD"]
    GHR --> FF["Daily Flow Forecast<br/>(feature_feed.py)"]
    FF --> FEED["forecast-archive branch<br/>feed/catalog.json + inputs/*.json"]
    GHR --> APP["OpenFlowMobile<br/>(iOS CoreML / Android TFLite)"]
    FEED --> APP
```

1. **Train & Gate (`ml_training.yml`):** Every Monday at 00:00 UTC on `dev` (or on `train/**` pushes / manual dispatch), trains the 3-member Keras ensemble (`lstm_model.h5`), evaluates held-out metrics (`quality_report.json` / `.md`), and runs the quality gate.
2. **Export (`openFlowML/export_mobile.py`):** Converts the canonical `.h5` ensemble into mobile formats and writes `manifest.json` (SHA-256 checksums, sizes, schema, tool versions):
   - **`lstm_model.mlpackage.zip`** — CoreML `mlprogram` for iOS 15+. Converted from a weight-identical **unrolled** copy of the 60+14-step LSTMs (because `coremltools` cannot convert Keras LSTM while-loops).
   - **`lstm_model.tflite`** — Float32 TFLite for Android, exported in strict `TFLITE_BUILTINS` mode (`manifest.tflite_mode == "builtins"`, so **no Flex delegate** is required).
   - **`lstm_model_int8.tflite`** — Optional dynamic-range int8 TFLite, shipped only when it passes the numerical parity gate (`manifest.tflite_int8_max_abs_diff`).
3. **Parity Testing (`.github/workflows/export.yml`):** `tests/test_export_parity.py` runs synthetic inputs through Keras, CoreML, and TFLite by exact tensor name and asserts agreement within `1e-3`.
4. **Verified Release (`release_model.yml`):** Automatically runs after every passing `Weekly ML Training` job on `dev`/`main` (or manually by `run_id`, with optional `prerelease=true` for test releases). `openFlowML/release_check.py` verifies all files, SHA-256 checksums, mobile export presence, and the passed quality gate before publishing a `model-YYYY.MM.DD` (or `-r2`, `-r3`, ...) GitHub Release.

---

## Release Bundle Contents

Every `model-YYYY.MM.DD` release attaches:

| File | Purpose |
|---|---|
| `lstm_model.mlpackage.zip` | CoreML `mlprogram` for iOS 15+ (unzip and load with `MLModel(contentsOf:)`) |
| `lstm_model.tflite` | Float32 TFLite for Android (`interpreter.getSignatureRunner("serving_default")`) |
| `lstm_model_int8.tflite` | Smaller int8 TFLite (present only when parity-verified) |
| `lstm_model.h5` | Canonical Keras model (source of truth for Python & conversions) |
| `manifest.json` | SHA-256 checksums, byte sizes, `tflite_mode`, tool versions, and schema summary |
| `scalers.json` | Per-column `{mean, scale, transform}` (`log1p` or `standard`) for scaling & inversion |
| `training_config.json` | Exact `encoder_days` (60), `decoder_days` (14), feature lists, quantiles, `flow_units`, and calibration metadata |
| `station_index.json` / `basin_index.json` | Maps `site_id` and HUC8 → embedding index (`0` = unseen fallback) |
| `upstream_gauges.json` / `basin_zones.json` / `station_attributes.json` | Registry metadata for upstream routing, basin rain/snow zones, and 18 EPA StreamCat catchment attributes |
| `quality_report.json` / `.md` | Held-out accuracy, quantile coverage, and quality gate verdict |

---

## Model I/O Contract Summary

### Inputs (named consistently across Keras, CoreML, and TFLite)
| Tensor | Dtype | Shape | Description |
|---|---|---|---|
| `encoder_input` | `float32` | `[1, 60, 42]` | Last 60 days of scaled history (`training_config.encoder_features`) |
| `decoder_input` | `float32` | `[1, 14, 32]` | Next 14 days of forecast-time features (`training_config.decoder_features`) |
| `persistence_input` | `float32` | `[1, 2]` | Last encoder-day scaled `[Min Flow, Max Flow]` |
| `station_input` | `int32` | `[1]` | `station_index[site_id]` (`0` if unseen) |
| `basin_input` | `int32` | `[1]` | `basin_index[huc8]` (`0` if unseen) |
| `static_input` *(optional)* | `float32` | `[1, 18]` | Present only when `training_config.static_features` is enabled (Phase 5) |

### Outputs
- **`persistence_plus_delta`** — `float32 [1, 14, 2]`: daily `[Min Flow, Max Flow]` point forecast in scaled space.
- **`flow_quantiles`** — `float32 [1, 14, 2, 5]`: non-crossing `[0.05, 0.25, 0.50, 0.75, 0.95]` quantiles in scaled space (slot `2` = 0.50 = point forecast).

### Inverting outputs to cfs
```python
def invert(z, params, flow_units="cfs", area_km2=None):
    x = z * params["scale"] + params["mean"]
    val = math.expm1(x) if params["transform"] == "log1p" else x
    if flow_units == "mm_day" and area_km2:
        val = val * area_km2 / 2.446575545
    return val
```
Because `expm1` and scaling are strictly monotonic, applying `invert()` elementwise to `flow_quantiles` yields valid cfs quantiles directly.

---

## Daily Mobile Feature Feed (Phase 4)

Assembling all 42 encoder and 32 decoder features on a phone requires hitting gridMET, NWS Stage IV, NWS gridpoints, NWPS, Open-Meteo ERA5-Land/Ensemble/Forecast, USGS, CO DWR, NRCS SNOTEL, USDM, and (optionally) authenticated NASA Earthdata. To avoid putting fragile scrapers or credentials into mobile binaries, the daily **Flow Forecast** workflow runs `openFlowML/feature_feed.py` against the newest `model-*` release and publishes compact (~22 KB), ready-to-run input tensors to the `forecast-archive` branch:

- **Catalog:** `https://raw.githubusercontent.com/tmart234/OpenFlow/forecast-archive/feed/catalog.json`
- **Station payload:** `https://raw.githubusercontent.com/tmart234/OpenFlow/forecast-archive/feed/inputs/<slug>.json`

Currently published daily slugs: `taos-box`, `royal-gorge`, `conejos`, `dolores`, `westwater`, `clear-creek`.

### Mobile client flow
1. Fetch the latest non-prerelease `model-*` GitHub Release (ignore pre-releases such as `dataset-cache` or test promotions) and verify every file's SHA-256 against `manifest.json`.
2. Compute or read `schema_sha256` from `training_config.json`.
3. Fetch `feed/catalog.json` and the target `feed/inputs/<slug>.json`.
4. Verify:
   - file `sha256` matches `catalog.json`,
   - `inputs_sha256` matches canonical JSON hash of `inputs`,
   - `schema_sha256` matches the downloaded model bundle's schema.
5. Pass `inputs` directly into CoreML (`MLModel`) or TFLite (`serving_default` signature) and invert `persistence_plus_delta` + `flow_quantiles` with `scalers.json`.

Rounding to 5 decimal places keeps payload size around ~22 KB per station with `< 1e-5` numerical parity against live Python inference (`ml_inference.predict_from_feed`).
