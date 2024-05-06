![](https://raw.githubusercontent.com/tmart234/OpenFlowColorado/main/assets/OpenFlowML_diagram.svg)
* We train in github actions
* We have a somewhat small dataset so we do not use CUDA + cuDNN (train on the CPU)
* we train a single LSTM 
* model uses multi-step (multiple time steps ahead) and multivariate (multiple features) time series forecasting


## Dataset Input Features (7 years of data)
* Historical Daily Flow data (Min + Max in CFS)
* day of year (sin/cos for seasonal patterns)
* Site Monitoring ID
* Snow Water Equivalent (SWE) data
* temperature data (min + max)

### Dataset Format
| Station ID | Basin ID | Day of Year Fraction | Day of Year (Sin) | Day of Year (Cos) | Current SWE % | Year Max SWE % | Flow Day 0 (Min) | Flow Day 0 (Max) | Temp Day 0 (Min) | Temp Day 0 (Max) |
|------------|----------|----------------------|--------------------|--------------------|----------------|----------------|------------------|------------------|------------------|------------------|
| ST001      | B1       | 0.123                | 0.6982            | 0.7159            | 45%            | 80%            | 140 cfs          | 160 cfs          | 66.2°F           | 68.0°F           |
| ST002      | B1       | 0.456                | 0.2730            | -0.9620           | 50%            | 85%            | 150 cfs          | 170 cfs          | 69.8°F           | 71.6°F           |
| ST003      | B2       | 0.789                | -0.9701           | 0.2426            | 55%            | 90%            | 160 cfs          | 180 cfs          | 73.4°F           | 75.2°F           |


#### Dynamically Generated Features
* Flow Lags
* Future temperature windows

| Flow Lag -1 Day | Flow Lag -3 Day | Flow Lag -7 Day | Temp Day +1 (Min) | Temp Day +1 (Max) | ... | Temp Day +14 (Min) | Temp Day +14 (Max) |
|-----------------|-----------------|-----------------|-------------------|-------------------|-----|--------------------|--------------------|
| 140 cfs         | 130 cfs         | 120 cfs         | 19°C              | 21°C              | ... | 21°C               | 23°C               |
| 150 cfs         | 140 cfs         | 130 cfs         | 20°C              | 22°C              | ... | 22°C               | 24°C               |
| 160 cfs         | 150 cfs         | 140 cfs         | 22°C              | 24°C              | ... | 24°C               | 26°C               |

## Model Input Features
* Historical Flows trend (3 and 7 day)
* Current Flow
* Site ID (Site specific characteristics)
* current + seasonal maximum SWE for the sub-watershed (HUC8; geolocation/region characteristics)
* Day of year (seasonal)
* current daily temp (min/max)
* Future Temperature Forecast for 14+ days (min/max)

## Model Prediction
* 14+ days of Flow predictions (min + max values)

## Hierarchical Embeddings
* Using a hierarchical structure we embed the broader watershed data first, then specialize with individual Station ID embedding.
  * Basin Fallback Mechanism: In training, we simulate unseen Station IDs by holding out some stations from batches. This forces model to rely on Watershed/Basin input only. We record trained stations in stations.txt. Then in inference, we implement this fallback by attempting to look up a given station in stations.txt
  * 'mask_zero=True' for the station_embedding layer, which helps omit the station embedding gracefully

## LSTM Refs
* [Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* RNNs that avoid the Long-term Dependency problem
* "The long term dependency problem is that, when you have larger network through time, the gradient decays quickly during back propagation. So training a RNN having long unfolding in time becomes impossible. But LSTM avoids this decay of gradient problem by allowing you to make a super highway (cell states) through time, these highways allow the gradient to freely flow backward in time."
* Good for time series forecasting problems

## Future Features to be considered
* Groundwater and/or soil moisture measurement data (predominate for Winter flow forecasting)
* Precipitation data (historical + forecasted; more predominate in North West and East Coast regions, not Colorado)