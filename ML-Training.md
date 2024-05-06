![](https://raw.githubusercontent.com/tmart234/OpenFlowColorado/main/assets/OpenFlowML_diagram.svg)
* We train in github actions
* We have a somewhat small dataset so we do not use CUDA + cuDNN (train on the CPU)
* we train a single LSTM 
* model uses multi-step (multiple time steps ahead) and multivariate (multiple features) time series forecasting


## Dataset Input Features (7 years of data)
* Historical Daily Flow data (Min + Max in CFS)
* day of year
* Site Monitoring ID
* Snow Water Equivalent (SWE) data
* temperature data (min + max)

## Model Input Features
* Historical Flows trend (3 and 7 day)
* Current Flow
* Site ID (Site specific characteristics)
* current + seasonal maximum SWE for the sub-watershed (HUC8; geolocation/region characteristics)
* Day of year (seasonal)
* current daily temp (min/max)
* FutureTemperature Forecast for 14+ days (min/max)

## Model Prediction
* 14+ days of Flow predictions (min + max values)

## LSTM Refs
* [Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* RNNs that avoid the Long-term Dependency problem
* "The long term dependency problem is that, when you have larger network through time, the gradient decays quickly during back propagation. So training a RNN having long unfolding in time becomes impossible. But LSTM avoids this decay of gradient problem by allowing you to make a super highway (cell states) through time, these highways allow the gradient to freely flow backward in time."
* Good for time series forecasting problems