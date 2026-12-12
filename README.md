# AQI-FORECASTING-ENGINE
AQI Forecasting: Predictive Insight Engine (Delhi)OverviewAn end-to-end supervised machine learning and classical time-series forecasting pipeline designed to predict daily Air Quality Index (AQI) levels for New Delhi, India. The project explores data cleaning, stationarity testing, leakage-free lag/rolling feature engineering, Gradient Descent optimization, bias-variance analysis, and classical time-series models (ARIMA & SARIMA) to generate an actionable 7-day future AQI forecast.Folder Structureaqi-forecasting-engine/
├── data/
│   └── city_day.csv                           # Raw historical daily air quality dataset
├── notebooks/
│   └── AQI_Forecasting_Delhi_Complete.ipynb   # Executed Jupyter Notebook (All 11 steps + inline charts)
├── reports/
│   ├── AQI_Project_Report.pdf                 # Final analytical report & theory definitions
│   └── figures/                               # Auto-saved high-resolution visualizations
│       ├── 01_daily_aqi_trend.png
│       ├── 02_monthly_seasonality.png
│       ├── 03_distribution_and_correlation.png
│       ├── 04_actual_vs_predicted.png
│       └── 05_7day_forecast.png
├── requirements.txt                           # Python dependencies
└── README.md                                  # Project documentation
Dataset Source & ScopeSource: Daily city-level air quality dataset (city_day.csv), filtered strictly to Delhi.Time Span: January 1, 2015 – December 31, 2024 (3,653 daily observations).Variables & Engineered Features:Target Variable: AQI (Air Quality Index)Pollutants Analyzed: PM2.5, PM10, NO2, SO2, CO, O3Engineered Features: Strictly shifted AQI lags (1, 2, 3, 7 days), shifted rolling averages (3-day, 7-day), and calendar indicators (Day, Month, Year, DayOfWeek).How to Run1. Clone the Repository & Install Dependenciesgit clone https://github.com/<your-username>/aqi-forecasting-engine.git
cd aqi-forecasting-engine
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn xgboost jupyter
2. Run the Jupyter Notebook (Local or Google Colab)Ensure city_day.csv is inside the data/ directory (or in the same folder as the notebook—the notebook locates it automatically).Launch Jupyter Notebook or upload to Google Colab:jupyter notebook notebooks/AQI_Forecasting_Delhi_Complete.ipynb
Click Run -> Run All Cells to execute all 11 workflow steps, render inline plots, and automatically export high-resolution charts to reports/figures/.Model Evaluation & Results SummaryAll models were trained on the oldest 80% of chronological data (2015-01-08 to 2023-01-01, 2,916 days) and evaluated on the latest 20% (2023-01-02 to 2024-12-31, 730 days):ModelTrain RMSETest MAETest MSETest RMSETest R2R^2R2Linear Regression (Gradient Descent)143.75123.2220,288.40142.44-0.0010Ridge Regression (L2 Regularized)143.71123.5020,334.84142.60-0.0033SARIMA (2,1,2)(1,0,1,7)144.18123.4220,338.52142.61-0.0035ARIMA (5,1,2)144.11123.4320,343.02142.63-0.0037Random Forest Regressor114.23124.4120,743.20144.02-0.0234XGBoost / Gradient Boosting112.76125.8321,435.75146.41-0.0576Naive Baseline ($AQI_{t-1}$)206.73170.8142,952.36207.25-1.1192Key Analytical TakeawaysStationarity: The Augmented Dickey-Fuller (ADF) test yielded an ADF statistic of -62.6025 ($p < 0.0001$), confirming strong stationarity across the 10-year Delhi series.Bias-Variance Trade-Off: Standardized Linear Regression via Gradient Descent (Test RMSE = 142.44) and Ridge Regression (Test RMSE = 142.60) generalize best, reducing out-of-sample RMSE by ~31% compared to the Naive Baseline (207.25). Tree ensembles (Random Forest and XGBoost) achieve lower training error (~113 RMSE) but higher test error (~145 RMSE), illustrating variance-driven overfitting on noisy daily observations.7-Day Future Forecast: Using recursive lag feeding without future data leakage, Delhi's forecasted AQI for January 1–7, 2025 ranges between 247.47 and 262.52 (Poor air quality category).
