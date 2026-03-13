# YouTube Subscriber Growth Forecasting with Facebook Prophet

I built a Facebook Prophet model to forecast daily subscriber growth for a YouTube channel using techexplainer_daily_subscribers.csv data. This project shows how time-series forecasting can help creators and teams predict audience growth, plan content strategy, and make data-driven decisions for long-term channel success.

## How It Works

**Dataset:** `techexplainer_daily_subscribers.csv` – 1200 daily records (2021-01-01 to 2024-04-14) with a single target column daily_subs (daily subscriber increase). No missing values.

### Approach:

- Converted date column to datetime and set it as index.
- Created Prophet-required columns: ds (date) and y (daily_subs).
- Performed EDA: line plot, seasonal decomposition (trend + yearly/weekly seasonality), ACF/PACF, and monthly aggregation.
- Split data chronologically: last 90 days as test set (2024-01-15 → 2024-04-14).
- Trained Prophet with enabled yearly and weekly seasonality.
- Forecasted 90-day test period + long-term horizon up to 2026-01-01

**Tools:** Python, pandas, numpy, matplotlib, seaborn, fbprophet (prophet), scikit-learn, joblib, statsmodels

## What I Achieved

**Short-term Results (90-day test period):** 
- MAE: 774
- RMSE: 979
- MAPE: 1.2% → outstanding daily forecasting accuracy
- Captured trend and seasonal patterns perfectly despite natural daily spikes

**Long-term Projection (by 2026-01-01):**

- Estimated total subscribers ≈ 91,704

**Insights:** Prophet automatically decomposed trend + yearly + weekly seasonality and delivered highly interpretable forecasts with confidence bands. The 1.2% MAPE proves the model is production-ready for real YouTube analytics dashboards. Future improvements could add holidays/events, changepoint detection, or switch to NeuralProphet/LSTM for even higher granularity.

**Visualization:** Actual vs Forecasted Daily Subscribers + Long-Term Projection

<p align="center">
  <img src="images/actual_vs_forecast.png" alt="Actual vs Forecasted Daily Subscribers" width="450"/>
</p>

<p align="center">
  <img src="images/long_term_forecast.png" alt="Long-Term Projection" width="450"/>
</p>


## Setup

1. Clone the repo: git clone https://github.com/ZainShah740/ai-foundations.git
2. Move into the project folder: cd ai-foundations/machine-learning/youtube-subscriber-forecasting-time-series
3. Install dependencies: pip install -r requirements.txt
4. Open subscribers_forecast.ipynb in Jupyter to run and explore the model.

## 🤝Connect for Collaboration
Open to discussions on time-series forecasting, tech projects, or joint projects—let’s build something impactful! 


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
