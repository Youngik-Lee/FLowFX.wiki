## 💹 FX Rate Prediction Model: Combined Machine Learning and Fluid Dynamics
​
This project implements a sophisticated foreign exchange (FX) rate prediction model that blends Machine Learning (ML) predictions and Technical Alpha Signals with a custom Navier-Stokes (NS) like fluid dynamics simulation for final calibration. The model aims to predict the next-step change (\Delta K/\Delta t) for a basket of currencies relative to the USD.
​
## 🚀 Model Architecture Overview
​
The core idea is to leverage the predictive power of statistical and ML models to determine the direction of the market, and then use a physically-inspired simulation (Navier-Stokes) to impose realistic constraints and smooth the final prediction.
​
### 1. Data & Feature Engineering
​The model uses historical FX rates (\mathbf{K}) as input.
​Targets (\mathbf{Y}): The daily change (\Delta K/\Delta t) for all non-USD currencies.
​Features (\mathbf{X}): The lagged percentage change of the FX rates.
​Signals: Time series features, statistical measures (covariance, correlation), and proprietary Alpha Signals are generated to capture market momentum and mean-reversion characteristics.
​
### 2. Predictive Models
​Two Multi-Output Regressors are trained to predict the \Delta K/\Delta t for all non-USD currencies simultaneously: