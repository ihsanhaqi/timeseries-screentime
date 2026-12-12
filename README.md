# timeseries-screentime

This project is a college mini project using primary dataset (collected on our own).

The dataset itself is based on 1 user and have 34 records, each record representing one day (screentime categories and sleep duration on the night).

Experimenting on 4 different types of regression:
- OLS Regression
- Lasso Regression (L1 Regularization)
- Ridge Regression (L2 Regularization)
- Elastic Net Regression (L1 + L2 Regularization)

The purpose of this project is to show the flaws and reality of using primary data in real cases. Sometimes the result may not seem as expected. Therefore we experiment and analyze the cause of the errors / bad results.

## Dataset & Variables

The raw dataset (datasetpka_used_data.csv) contains **35 daily records** (from `27/09` to `31/10`), with all duration values recorded in **hours** (using comma decimal separators in the CSV). After creating the 1-day lag feature and dropping the first row (`27/09`), **34 effective records** (`28/09` to `31/10`) are used in the modeling experiments.

### Raw Variables

| Variable | Description | Unit / Format | Role in Project |
| :--- | :--- | :--- | :--- |
| `date` | Calendar date of the observation | `DD/MM` | **Time Index** — Parsed and sorted chronologically to preserve time-series order for `TimeSeriesSplit` walk-forward validation; not used as a model feature. |
| `daily_time` | Total daily smartphone screen time | Hours | **Dropped Feature** — Excluded before modeling because it is the sum of the four app categories (`r = 0.999964`), which causes severe multicollinearity. |
| `social_apps` | Daily screen time spent on social media apps | Hours | **Predictor (X)** — Independent feature representing social app usage. |
| `video_apps` | Daily screen time spent on video/streaming apps | Hours | **Predictor (X)** — Independent feature representing video app usage (strongest negative correlation with `sleep_dur`, `r = -0.5603`). |
| `games_apps` | Daily screen time spent on gaming apps | Hours | **Predictor (X)** — Independent feature representing gaming usage. |
| `others_apps` | Daily screen time spent on other app categories | Hours | **Predictor (X)** — Independent feature representing remaining app usage. |
| `sleep_dur` | Sleep duration on that night | Hours | **Target (y)** — Dependent variable being predicted by the regression models. |

### Engineered Variable (in Notebook)

| Variable | Description | Unit / Format | Role in Project |
| :--- | :--- | :--- | :--- |
| `sleep_dur_lag1` | Previous day's sleep duration (`sleep_dur.shift(1)`) | Hours | **Optional Lag Predictor ($X$)** — Added in the *With Lag* experiment scenario to test whether prior sleep duration helps predict current sleep duration (weak autocorrelation, `r = 0.1211`). |
