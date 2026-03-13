# Forecasting Energy Load and Solar Generation with ARIMA

I build ARIMA models to forecast hourly energy load and solar generation using the `TimeSeries_TotalSolarGen_and_Load_IT_2016.csv` dataset. This project forecasts hourly energy load and solar generation using ARIMA, delivering precise insights for efficient energy management.

## Dataset Description

The energy_data.csv dataset (8784 rows, 3 columns) covers hourly data for 2016, including utc_timestamp (datetime), IT_load_new (energy demand, float64, 72 missing values), and IT_solar_generation (solar production, int64). The goal is to predict future values of load and solar generation.

## How It Works

**Preprocessing:** Converted utc_timestamp to pandas datetime and filled 72 missing values in IT_load_new with forward fill (.ffill()). Plotted series to identify trends.

**Exploratory Data Analysis:** Performed Augmented Dickey-Fuller (ADF) tests (p-value < 0.05, confirming stationarity, d=0 for ARIMA) and analyzed ACF/PACF plots to select ARIMA parameters (p=2, q=2).

**Modeling:** Split data 80/20 (time-order preserved), trained ARIMA(2,0,2) models for IT_load_new and IT_solar_generation, and forecasted test set values.

**Evaluation:** Computed RMSE (7714.95 for load, 2486.15 for solar) to assess accuracy.

**Tools:** Python, pandas, numpy, statsmodels, scikit-learn, matplotlib, seaborn, joblib.

## What I Achieved

**Results:** Achieved RMSE of 7714.95 for energy load and 2486.15 for solar generation, with ARIMA capturing general trends in both series.

**Insights:** Built a concise pipeline (~17–19 lines) for cleaning, analysis, and forecasting. ARIMA smoothed short-term fluctuations, suggesting potential for advanced models. Challenges included handling missing values (resolved with forward fill) and determining ARIMA parameters (guided by ACF/PACF). Future improvements could explore LSTMs, exogenous variables (e.g., load-solar relationships), or a dashboard.

**Visualization:** Actual vs Predicted Energy Load 

<p align="center">
  <img src="images/actual_vs_predicted_load.png" alt="Actual vs Predicted Forecasting of Energy Load " width="450"/>
</p>
The predicted load line appears smoother and flatter compared to the actual values because ARIMA captures the overall trend rather than short-term fluctuations, demonstrating the model’s ability to forecast general patterns

## Setup

1. Clone the repo: git clone https://github.com/ZainShah740/ai-foundations.git
2. Move into the project folder: cd ai-foundations/machine-learning/solar-load-forecasting-time-series
3. Install dependencies: pip install -r requirements.txt
4. Open load-solar_forecasting.ipynb in Jupyter to explore the pipeline.

## 🤝Connect for Collaboration
Open to discussions on ML, tech innovations, or joint projects—let’s build impactful AI solutions!  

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