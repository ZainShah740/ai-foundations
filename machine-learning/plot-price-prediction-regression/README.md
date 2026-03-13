# Plot Price Prediction with XGBoost Regressor

I developed XGBoost Regressor to deliver precise price estimates based on property and location features by using data set "new_multanplots.csv" My mission is to empower real estate decision-making with AI-driven insights, enabling accurate plot price predictions in Multan, Pakistan, to support buyers, sellers, and developers.

## Dataset Description

The `multan_plot_prices.csv` dataset (208 rows, 15 columns) includes one categorical feature (Colony) and 14 numerical features (e.g., Size in Marla, Phase, Block, Zone, Side, Park Facing, Market Facing, Near Mosque, Near School, Electricity, Natural Gas, WASA), with Price (in Lacs) as the target. 

## How It Works

**Exploratory Data Analysis:** Analyzed feature distributions, skewness, and correlations using boxplots and histograms. 

**Preprocessing & Feature Engineering:** One-hot encoded the Colony column. Log-transformed Size in Marla to reduce skewness, applied StandardScaler to it, and left binary features unscaled. Used ColumnTransformer and Pipeline for automated preprocessing and model fitting. Split data into 80/20 train-test sets.

**Modeling:** Trained an XGBoost Regressor, chosen for its ability to capture non-linear patterns and robustness to skewed data. Integrated into a Pipeline for consistent preprocessing and prediction.

**Tools:** Python, pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn, joblib.

## What I Achieved

**Results:** Achieved an R² score of 0.901 (~90% variance explained), with MAE of 4.216 Lacs, RMSE of 7.820 Lacs, and MAPE of 9.28%, indicating strong predictive performance.

**Insights:** The preprocessing pipeline (log transformation, one-hot encoding) and XGBoost’s robustness ensured accurate predictions. Challenges included handling Size in Marla’s skewness (addressed via log transformation) and visualizing binary feature impacts. Future work could explore Random Forest, LightGBM, or SHAP for feature importance.

**Visualization:** Residual distribution of XGBoost model predictions 
<p align="center">
  <img src="images/residual_distribution.png" alt="Residual distribution of XGBoost model predictions " width="450"/>
</p>

## Setup

1. Clone the repo: git clone https://github.com/ZainShah740/ai-foundations.git
2. Move into the project folder: cd ai-foundations/machine-learning/plot-price-prediction-regression
3. Install dependencies: pip install -r requirements.txt
4. Open plot_price_prediction.ipynb in Jupyter to explore the model.
5. Load the model: model = joblib.load('xgboost_plot_price_model.pkl') for predictions.

## 🤝Connect for Collaboration
Open to discussions on ML, tech innovations, or joint projects—let’s build something impactful! 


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
