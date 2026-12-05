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

Additional competition files may be stored locally but are not required
to execute the original coursework notebooks.

Users are responsible for complying with the applicable Kaggle competition
rules, dataset licenses, and access requirements.

## Scope

The Retail Return Risk notebook includes dataset
exploration, preprocessing, classification,
hyperparameter optimization, and model evaluation.

The Horse Health Prediction notebook includes
multiclass classification, group-aware validation,
missing-value preprocessing, and model evaluation.

The remaining two notebooks focus on
preliminary dataset exploration.

No competition submissions are generated.
