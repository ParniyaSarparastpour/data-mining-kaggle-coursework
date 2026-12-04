# Data Mining Coursework — Kaggle Dataset Exploration

An undergraduate Data Mining coursework portfolio covering four
Kaggle-based dataset exploration tasks using Python, Pandas,
and Jupyter Notebooks.

![Python](https://img.shields.io/badge/Python-3.11.9-3776AB)
![Pandas](https://img.shields.io/badge/Pandas-2.2.3-150458)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)
![Coursework](https://img.shields.io/badge/Project-Academic-64748B)

## Author

**Parnia Sarparastpour**

Islamic Azad University, Science and Research Branch  
Tehran, Iran

- Course: Data Mining
- Academic level: Undergraduate
- Year: 2026
- Project type: Individual academic coursework

## Project Overview

This repository presents four dataset exploration exercises
completed as part of an undergraduate Data Mining course.

The coursework focuses on understanding dataset structures,
feature types, missing values, target variables, and different
machine learning problem formulations.

The original coursework has been reorganized to improve
documentation, portability, readability, and reproducibility
while preserving its introductory analytical scope.

## Coursework Notebooks

| Notebook | Problem domain | Target |
|---|---|---|
| [01 - Retail Return Risk](notebooks/01_Retail_Return_Risk.ipynb) | Binary Classification | returned |
| [02 - Horse Health Prediction](notebooks/02_Horse_Health_Prediction.ipynb) | Multi-Class Classification | outcome |
| [03 - Time Series Forecasting](notebooks/03_Time_Series_Forecasting.ipynb) | Regression and Time Series | sales |
| [04 - Song Recommender System](notebooks/04_Song_Recommender_System.ipynb) | Rating Prediction | rating |

## Dataset Summary

| Dataset | Training records | Test records | Train columns | Test columns |
|---|---:|---:|---:|---:|
| Retail Return Risk | 200,000 | 50,000 | 16 | 15 |
| Horse Health Prediction | 988 | 247 | 29 | 28 |
| Time Series Forecasting | 2,974,158 | 26,730 | 6 | 5 |
| Song Recommender System | 5,318,229 | 1,063,645 | 3 | 2 |
| **Total records** | **8,493,375** | **1,140,622** | - | - |

A combined total of **9,633,997 training and test records**
were inspected across the four datasets during local validation.

## Key Observations

### 1. Retail Return Risk

- Binary classification problem.
- Target variable: returned.
- No missing values detected in the training or test datasets.
- Potentially anomalous values were identified during data preview.

### 2. Horse Health Prediction

- Multi-class classification problem.
- Three target classes: lived, died, and euthanized.
- 586 missing values across 12 training columns.
- 179 missing values in the test dataset.

### 3. Time Series Forecasting

- Retail sales regression and temporal forecasting problem.
- Training period: January 1, 2013 - July 31, 2017.
- Test period: August 1-15, 2017.
- Forecast horizon: 15 days.
- No missing values detected in the main training or test datasets.

### 4. Song Recommender System

- Numerical rating prediction problem.
- 755,695 unique users in the training dataset.
- 185,615 unique songs in the training dataset.
- Ratings range from 1 to 10 in increments of 0.25.
- No missing values or duplicate user-song pairs detected
  within either the training or test dataset.

## Technical Skills

- Python programming
- Pandas DataFrame operations
- CSV data ingestion
- Dataset structure inspection
- Data type identification
- Missing-value analysis
- Preliminary data quality assessment
- Large-scale tabular data handling
- Reproducible notebook organization
- Understanding classification, regression, time series,
  and recommendation problem formulations

## Repository Structure

    data-mining-kaggle-coursework/
    |-- README.md
    |-- requirements.txt
    |-- .gitignore
    |-- data/
    |   |-- README.md
    |-- notebooks/
        |-- 01_Retail_Return_Risk.ipynb
        |-- 02_Horse_Health_Prediction.ipynb
        |-- 03_Time_Series_Forecasting.ipynb
        |-- 04_Song_Recommender_System.ipynb

## Environment

The notebooks were executed locally using:

| Component | Version |
|---|---|
| Python | 3.11.9 |
| Pandas | 2.2.3 |
| NumPy | 1.26.4 |
| IPyKernel | 7.4.0 |
| Jupyter | 1.1.1 |
| Operating system | Windows |

## Getting Started

### 1. Create a virtual environment

From the repository root:

    python -m venv .venv

Activate the environment on Windows PowerShell:

    .\.venv\Scripts\Activate.ps1

On Linux or macOS:

    source .venv/bin/activate

### 2. Install dependencies

    python -m pip install -r requirements.txt

### 3. Prepare the datasets

Follow the [Dataset Setup Guide](data/README.md)
to obtain the datasets and place the required CSV files
in their corresponding local directories.

Raw datasets are intentionally excluded from this repository.

### 4. Launch Jupyter

    python -m jupyter notebook

Open the desired notebook and execute its cells in order.

Alternatively, open the notebooks using Visual Studio Code
with the Python and Jupyter extensions installed.

## Local Validation

All four notebooks were executed locally with:

- 30 executed code cells.
- Zero recorded execution errors.
- Zero empty code cells.
- Valid Jupyter notebook structures.
- No detected Windows absolute paths in the final path scan.

Additional dataset checks were performed separately to verify
record counts, missing values, date ranges, and selected
dataset-specific statistics.

These checks do not constitute a comprehensive data quality audit
or an independent reproduction study.

## Scope and Limitations

This repository documents introductory academic coursework,
not an end-to-end machine learning system.

No predictive models, recommendation algorithms, forecasting
models, or frequent pattern mining algorithms were implemented.

No model accuracy, predictive performance, or Kaggle leaderboard
results are claimed.

The absence of missing values or duplicate rows does not
guarantee complete dataset quality.

## Dataset Attribution

The datasets originate from Kaggle competitions referenced
in the [Dataset Setup Guide](data/README.md).

Dataset ownership and usage rights remain with their
respective owners. Access and use are subject to the
applicable competition rules and dataset terms.

## Academic Context

This repository forms part of an individual academic portfolio
demonstrating foundational experience in Data Mining,
data exploration, and Python-based data analysis.

It complements more advanced machine learning and software
engineering projects in the author's academic portfolio.
