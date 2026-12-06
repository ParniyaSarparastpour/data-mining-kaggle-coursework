# Dataset Setup

The datasets used in this coursework originate from Kaggle competitions.

Raw datasets are not included in this repository because of file-size considerations and dataset redistribution restrictions.

## Dataset Sources

| Dataset | Local directory | Required files |
|---|---|---|
| E-Commerce Return Risk | retail_returns/ | train.csv, test.csv |
| Horse Health Prediction | horse_health/ | train.csv, test.csv |
| Retail Sales Time Series Forecasting | time_series/ | train.csv, test.csv |
| Song Recommender System | song_recommendation/ | train.csv, test.csv |

## Kaggle Sources

1. E-Commerce Returns: Who Will Send It Back?
   https://www.kaggle.com/competitions/retail-return-risk-modeling

2. Horse Health Prediction
   https://www.kaggle.com/competitions/horse-health-prediction

3. Time Series Forecasting
   https://www.kaggle.com/competitions/cs-639-p-5-spring-26-time-series-forecasting

4. Song Recommender System
   https://www.kaggle.com/competitions/cmpe-256-s-26-song-recommender-system

## Directory Structure

Place the downloaded CSV files in their corresponding directories:

    data/
        retail_returns/
            train.csv
            test.csv
        horse_health/
            train.csv
            test.csv
        time_series/
            train.csv
            test.csv
        song_recommendation/
            train.csv
            test.csv

Additional competition files may be stored locally.
Consult each notebook for optional supporting data files
and dataset-specific configuration.

Users are responsible for complying with the applicable Kaggle competition
rules, dataset licenses, and access requirements.

## Time Series Forecasting Protocol

- Training records: 2,974,158
- Competition test records: 26,730
- Historical period: January 1, 2013 - July 31, 2017
- Competition forecast period: August 1-15, 2017
- Forecast horizon: 15 days
- Target variable: sales
- Primary evaluation metric: RMSLE

The labeled historical data support chronological
model development and hold-out evaluation.

The competition test dataset does not contain
observed sales values and is not used to calculate
hold-out performance metrics.

Raw datasets remain excluded from the repository.

## Song Recommender System Protocol

- Labeled interactions: 5,318,229
- Competition test interactions: 1,063,645
- Unique users: 755,695
- Unique songs: 185,615
- Rating range: 1-10
- Target variable: rating
- Primary prediction metric: RMSE
- Training partition: 80%
- Validation partition: 10%
- Hold-out partition: 10%
- Random seed: 42

User and song identifiers represent categorical identities.

Sparse matrix representations are used to handle the
large user-item interaction space efficiently.

The labeled interactions support model development,
validation, and independent hold-out evaluation within
the supplied dataset.

The competition test dataset does not contain observed
ratings and is not used to calculate hold-out metrics.

Raw datasets remain excluded from the repository.

## Scope

The Retail Return Risk notebook includes dataset
exploration, preprocessing, classification,
hyperparameter optimization, and model evaluation.

The Horse Health Prediction notebook includes
multiclass classification, group-aware validation,
missing-value preprocessing, and model evaluation.

The Time Series Forecasting notebook includes
retail sales analysis, temporal feature engineering,
chronological validation, regression modeling,
hyperparameter optimization, and forecast evaluation.

The Song Recommender System notebook includes
data quality assessment, behavioral clustering,
dimensionality reduction, collaborative rating prediction,
and computational evaluation.

No Kaggle leaderboard results are claimed.
