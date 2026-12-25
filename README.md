Time Series Analysis & Forecasting

A comprehensive collection of Jupyter Notebooks, datasets, and theoretical study notes covering fundamental to advanced time series analysis, statistical testing, decomposition, and forecasting techniques in Python.

Repository Structure

Show Code
Download diagram SVG

Key Topics Covered


1. Exploratory Analysis & Fundamentals

• Data Exploration (eda.ipynb): Date-time indexing, resampling, rolling statistics, and missing value handling.
• Stochastic Processes (whitenoise_randomwalk.ipynb): Understanding white noise, random walks, and drift.
• Series Decomposition (decomposition.ipynb): Additive and multiplicative decomposition into trend, seasonal, and residual components.

2. Stationarity & Correlation Diagnostics

• Stationarity Testing (stationary_test.ipynb): Augmented Dickey-Fuller (ADF) and KPSS tests, differencing, and log transformations.
• Correlation Analysis (ACF_PACF.ipynb): Interpreting Autocorrelation (ACF) and Partial Autocorrelation (PACF) plots for lag selection.

3. Smoothing & Forecasting Models

• Smoothing Methods (Smoothing_tecghniques.ipynb): Simple Moving Average (SMA), Exponentially Weighted Moving Average (EWMA), and Holt-Winters Exponential Smoothing.
• Statistical & ML Forecasting (Forecating_models.ipynb, model.ipynb): Autoregressive and moving average model families, hyperparameter tuning, and error metric evaluation (MAE, RMSE, MAPE).
• Prophet (prophet.ipynb): Trend changepoints, multi-period seasonality, and holiday effects using holidays_events.csv.

Datasets Included


File	Description	Granularity
PJME_hourly.csv
	Historical electricity consumption (MW) for PJM East	Hourly
air_pass.csv
	Classic Box-Jenkins international airline passenger totals	Monthly
day.csv
	Aggregated daily demand and weather/seasonal features	Daily
hour.csv
	Granular hourly demand and temporal features	Hourly
holidays_events.csv
	National/regional holidays and special calendar events	Daily

Datasets IncludedExport to Sheets

Reference Notes

• TIME_SERIES I.pdf: Core mathematical definitions, autocorrelation, stationarity conditions, and decomposition theory.
• TIME_SERIES_II.pdf: Forecasting architectures, smoothing equations, and model diagnostics.

Getting Started

1. Clone the repositorybash
git clone https://github.com/adhil-pc/Time-Series.git
cd Time-Series
Use code with caution.
2. Install dependenciesbash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn prophet jupyter
Use code with caution.
3. Launch Jupyter Notebookbash
jupyter notebook
Use code with caution.
