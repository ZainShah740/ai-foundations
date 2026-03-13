# Diabetes Risk Prediction with Decision Tree Classifier

I developed a Decision Tree Classifier to predict diabetes risk (diabetic or non-diabetic) using clinical and demographic features from diabetes.csv. This project showcases how machine learning can support early diabetes detection, providing actionable insights for healthcare decision-making.

## How It Works

**Dataset:** "diabetes.csv" with 912 entries and 19 columns, including Age, Gender, Region, Weight, BMI, Waist, Systolic_BP, Diastolic_BP, Family_History, HbA1c, Blood_Sugar, Vision_Issue, Exercise, Thirst, Sugar_In_Urine, Diabetes_Duration, Nephropathy, HDL, and a binary target (Outcome: 0=non-diabetic, 1=diabetic).

### Approach:

**EDA:** Analyzed data shape, distributions, skewness, outliers (via boxplots), target balance, and feature correlations (via heatmaps).

**Preprocessing:** Renamed columns for clarity, confirmed no null values, skipped scaling/transformations due to Decision Trees’ robustness.

**Modeling:** Trained a Decision Tree Classifier using GridSearchCV (cv=5) with best parameters. Used stratified train-test split.

**Tools:** Python, pandas, numpy, scikit-learn, matplotlib, seaborn, joblib.

## What I Achieved

**Results:** Achieved ~98.79% cross-validation accuracy and 100% test set accuracy. Confusion matrix shows perfect classification.

**Insights:** Decision Trees handled outliers and skewed features effectively. Hyperparameter tuning via GridSearchCV ensured optimal performance. Future work could explore ensemble methods (e.g., Random Forests) for marginal improvements.

**Visualization:** Confusion Matrix of Model Predictions
<p align="center">
  <img src="images/confusion_matrix.png" alt="Confusion Matrix of Model Predictions" width="450"/>
</p>

## Setup

1. Clone the repo: git clone https://github.com/ZainShah740/ai-foundations.git
2. Move into the project folder: cd ai-foundations/machine-learning/diabetes-prediction-classification
3. Install dependencies: pip install -r requirements.txt
4. Open diabetes_prediction.ipynb in Jupyter to run and explore the model.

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
