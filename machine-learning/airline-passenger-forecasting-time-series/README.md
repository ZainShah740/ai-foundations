# Airline Passenger-Miles Forecasting with Holt-Winters Exponential Smoothing

I built a Holt-Winters Exponential Smoothing model to forecast monthly U.S. airline passenger-miles using the classic airmiles.csv dataset. This project showcases how a interpretable time series method can capture strong trend + yearly seasonality with outstanding accuracy — ideal for aviation analytics and strategic planning.

## How It Works

**Dataset:** `airmiles.csv` — monthly U.S. airline passenger-miles (in thousands) with clear upward trend and 12-month seasonality.

### Approach:

- Converted Month column to datetime and set as index
- Performed EDA: time series plot, seasonal decomposition (additive, period=12), ACF/PACF analysis
- Chronological train-test split (last ~20% held out as test)
- Trained Holt-Winters (additive trend + additive seasonality, seasonal_periods=12) on training data
- Generated forecasts for the test period and visualized alongside actuals

**Tools:** Python, pandas, numpy, matplotlib, seaborn, scikit-learn, joblib, statsmodels

## What I Achieved

**Results:** 
- R²: 0.973 → excellent fit
- RMSE: ~999.97
- MAE: 941.60
The model perfectly captures both long-term growth and yearly seasonal peaks (summer travel surges) while gracefully smoothing random noise.

**Insights:** Holt-Winters required zero stationarity checks, no differencing, and no complex feature engineering — yet outperformed expectations on this benchmark dataset. Future work could explore multiplicative seasonality or add external regressors (holidays, fuel prices) for even sharper forecasts.

**Visualization:** Holt-Winters Forecast vs Actual Passenger-Miles

<p align="center">
  <img src="images/holt_winters_forecast.png" alt="Holt-Winters Forecast vs Actual Passenger-Miles" width="450"/>
</p>

## Setup

1. Clone the repo: git clone https://github.com/ZainShah740/ai-foundations.git
2. Move into the project folder: cd ai-foundations/machine-learning/airline-passenger-forecasting-time-series
3. Install dependencies: pip install -r requirements.txt
4. Open airline-passenger-forecasting-time-series.ipynb in Jupyter to run and explore the model.

## 🤝Connect for Collaboration
Open to collaborations on time-series forecasting, ML systems, or joint projects—let’s build something impactful! 


- <a href="https://www.linkedin.com/in/zain-shah-871aa532a">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linkedin/linkedin-original.svg" width="20" height="20"/> LinkedIn
  </a>

- <a href="https://x.com/zainshah_x">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/twitter/twitter-original.svg" width="20" height="20"/> Twitter (X)
  </a>

- <a href="mailto:btenmeten12345@gmail.com">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/google/google-original.svg" width="20" height="20"/> Gmail
  </a>

Star if useful, and check my profile for more projects!
