# Applied Data Mining - Academic Coursework Portfolio

An undergraduate Data Mining coursework portfolio covering four
applied machine learning and data mining projects using Python,
Pandas, Scikit-learn, and Jupyter Notebooks.

![Python](https://img.shields.io/badge/Python-3.11.9-3776AB)
![Pandas](https://img.shields.io/badge/Pandas-2.2.3-150458)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)
![Coursework](https://img.shields.io/badge/Project-Academic-64748B)

## Author

**Parnia Sarparastpour**

Islamic Azad University, Science and Research Branch  
Tehran, Iran

- Course: Fundamentals of Data Mining
- Academic level: Undergraduate
- Year: 2026
- Project type: Individual academic coursework

## Project Overview

This repository presents four applied data mining projects
completed within an undergraduate Data Mining course.

The projects cover binary classification, multiclass
classification, time series forecasting, clustering,
dimensionality reduction, and recommendation systems.

The experimental workflows include data quality assessment,
preprocessing, model development, hyperparameter selection,
validation, error analysis, and computational evaluation.

## Academic Portfolio and Documentation

The complete academic portfolio includes 20 technical reports
in English and Persian, covering data engineering fundamentals,
pandas, and four applied data mining projects.

The reports complement the computational notebooks through
mathematical foundations, methodological explanations,
experimental analysis, visualizations, and discussion of limitations.

### Portfolio Access

- [Complete Academic Portfolio](https://drive.google.com/drive/folders/1h4CIttBRQCwRwRlI8iNlqU2CtVIkj6fD?usp=sharing)
- [Coursework Overview (PDF)](https://drive.google.com/file/d/1yA5CSUZxTdnu-eoVc6Mjm8NkG-PjbtoJ/view?usp=drive_link)
- [Data Engineering Fundamentals](https://drive.google.com/drive/folders/1SLsSowTnXDw4q_1Jw09HB2KSMSuvXxT3?usp=drive_link)
- [Pandas Fundamentals](https://drive.google.com/drive/folders/1erfEz0osYtC1tgr1T52WlXF4dgSKMkcz?usp=drive_link)
- [Applied Data Mining Reports](https://drive.google.com/drive/folders/1A85PsOj5J22-WJXrxbGVNtGSfk18OTsU?usp=drive_link)

### Project Documentation and Source Code

| Project | Problem Domain | Source Code | Technical Reports |
|---|---|---|---|
| Retail Return Risk | Binary Classification | [Notebook](notebooks/01_Retail_Return_Risk.ipynb) | [EN / FA Reports](https://drive.google.com/drive/folders/1_8u9_ThibU0q5VoEaTdaWm1pbzlOMNBG?usp=drive_link) |
| Horse Health Prediction | Multiclass Classification | [Notebook](notebooks/02_Horse_Health_Prediction.ipynb) | [EN / FA Reports](https://drive.google.com/drive/folders/1uvC45RpWKcUv867llIlEdYdQG61iagks?usp=sharing) |
| Time Series Forecasting | Regression and Forecasting | [Notebook](notebooks/03_Time_Series_Forecasting.ipynb) | [EN / FA Reports](https://drive.google.com/drive/folders/1EW2mQG_xfikI3K2su7v7zmajOncnLaQt?usp=drive_link) |
| Song Recommender System | Clustering and Collaborative Filtering | [Notebook](notebooks/04_Song_Recommender_System.ipynb) | [EN / FA Reports](https://drive.google.com/drive/folders/1QV8JQJa-3AOMYQ7WwGbhyg8YqmYb8fXU?usp=drive_link) |

The documentation represents individual undergraduate academic
coursework and applied machine learning experiments. It does not
constitute peer-reviewed research publications.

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

- Leakage-aware model validation
- Temporal feature engineering
- Supervised model optimization
- Unsupervised learning and cluster analysis
- Linear and nonlinear dimensionality reduction
- Collaborative filtering and sparse matrix computation
- Computational performance analysis
- Experimental reproducibility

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

## Applied Data Mining: Retail Return Risk

The retail return risk notebook extends dataset exploration
to supervised binary classification, including:

- Data quality diagnostics
- Leakage-aware preprocessing
- Stratified training and hold-out partitioning
- Dummy Classifier
- Decision Tree
- K-Nearest Neighbors
- Gaussian Naive Bayes
- Linear Support Vector Machine
- Hyperparameter optimization
- Numerical convergence analysis
- Computational performance evaluation

### Experimental Summary

| Metric | Result |
|---|---:|
| Labeled records | 200,000 |
| Training partition | 160,000 |
| Hold-out partition | 40,000 |
| Processed features | 22 |
| Evaluated model configurations | 9 |
| Hyperparameter combinations | 45 |
| Grid-search CV fits | 135 |

The optimized Linear SVM was selected using
cross-validation ROC-AUC before hold-out evaluation.

The Horse Health Prediction notebook also includes applied multiclass classification.
The Time Series Forecasting notebook includes chronological forecasting and comparative regression analysis.
The Song Recommender System notebook includes clustering, dimensionality reduction, and collaborative rating prediction.

## Applied Data Mining: Horse Health Prediction

The notebook investigates multiclass prediction
of horse health outcomes using supervised learning.

| Metric | Result |
|---|---:|
| Labeled records | 988 |
| Training partition | 803 |
| Hold-out partition | 185 |
| Encoded features | 123 |
| Evaluated model configurations | 9 |
| Cross-validation folds | 5 |
| Selected model | Tuned SVM |
| Hold-out Micro F1 | 0.6811 |
| Hold-out Macro F1 | 0.6736 |
| Hold-out Macro ROC-AUC | 0.8606 |

Hospital identifiers are excluded from predictive
features and used for group-aware data partitioning.

The experiments represent academic classification
analysis rather than a clinically validated system.

## Applied Data Mining: Time Series Forecasting

The notebook investigates retail sales forecasting
using historical sales, calendar information,
and promotional features.

### Methodology

- Data quality and temporal consistency analysis
- Sales distribution and logarithmic transformation
- Chronological training and validation
- Historical Mean baseline
- Seasonal Naive forecasting
- Ordinary Least Squares regression
- Ridge regression
- K-Nearest Neighbors regression
- Histogram Gradient Boosting
- Hyperparameter optimization
- Permutation feature importance
- Forecast error analysis
- Computational performance evaluation

### Experimental Summary

| Metric | Result |
|---|---:|
| Labeled records | 2,974,158 |
| Competition test records | 26,730 |
| Stores | 54 |
| Product families | 33 |
| Forecast horizon | 15 days |
| Hold-out records | 26,730 |
| Evaluated configurations | 10 |
| Selected model | Tuned Histogram Gradient Boosting |
| Hold-out RMSLE | 0.400694 |
| Hold-out MAE | 59.80 |
| Hold-out R2 | 0.97104 |
| Hold-out WAPE | 12.73% |
| RMSLE reduction vs. 21-day reference | 25.97% |

The forecasting protocol preserves chronological
separation between training, validation, and hold-out
observations.

Historical sales features are constructed using
information available before the forecast origin.

Future promotional information is assumed to be
available at prediction time.

The results represent local academic experiments,
not Kaggle leaderboard performance or independently
validated production forecasts.

## Applied Data Mining: Song Recommender System

The notebook investigates large-scale user-song interactions,
unsupervised behavioral analysis, and numerical rating prediction.

### Methodology

- Data quality and duplicate interaction analysis
- Rating distribution and interaction sparsity analysis
- Behavioral user profiling
- Feature standardization
- K-Means clustering
- DBSCAN clustering
- Agglomerative clustering with Ward linkage
- Elbow and K-distance analysis
- Hierarchical dendrogram visualization
- Silhouette and cluster stability evaluation
- Principal Component Analysis (PCA)
- t-Distributed Stochastic Neighbor Embedding (t-SNE)
- Sparse user-item matrix representation
- Global, user, and item mean baselines
- Regularized bias modeling
- Residual Singular Value Decomposition (SVD)
- Cold-start and prediction error analysis
- Computational performance evaluation

### Experimental Summary

| Metric | Result |
|---|---:|
| Labeled interactions | 5,318,229 |
| Competition test interactions | 1,063,645 |
| Unique users | 755,695 |
| Unique songs | 185,615 |
| Training interactions | 4,254,583 |
| Validation interactions | 531,823 |
| Hold-out interactions | 531,823 |
| Evaluated prediction configurations | 10 |
| Selected model | Regularized Item Mean |
| Hold-out RMSE | 1.705215 |
| Hold-out MAE | 1.382710 |
| Hold-out MSE | 2.907757 |
| Hold-out R2 | 0.029821 |
| RMSE reduction vs. Global Mean | 1.50% |

### Unsupervised Learning Results

| Method | Result |
|---|---:|
| Behavioral K-Means Silhouette | 0.38295 |
| Behavioral DBSCAN Silhouette | 0.46637 |
| Behavioral Agglomerative Silhouette | 0.34458 |
| Behavioral PCA explained variance | 83.17% |
| Behavioral t-SNE trustworthiness | 0.99526 |

The rating prediction model is selected using validation
performance before final hold-out evaluation.

Numerical user and song identifiers are treated as categorical
identities rather than meaningful behavioral distances.
Behavioral clustering uses aggregated user interaction features.

The selected model provides a modest improvement over the
global mean baseline. Predictive performance remains limited
by factors including extreme interaction sparsity.

The experiments evaluate explicit rating prediction rather
than production-level personalized ranking.

## Local Validation

The expanded Retail Return Risk notebook contains:

- 140 notebook cells.
- 95 executed code cells.
- Zero recorded execution errors.
- Successful final validation checks.
- Successful numerical convergence of both final SVM models.

The expanded Horse Health Prediction notebook contains:

- 103 notebook cells.
- 79 executed code cells.
- Zero recorded execution errors.
- Nine evaluated model configurations.
- Successful final validation checks.

The Time Series Forecasting notebook contains:

- 100 notebook cells.
- 60 executed code cells.
- Zero recorded execution errors.
- Ten evaluated forecasting configurations.
- Successful forecast window and metric validation checks.
- Dataset SHA-256 checksums.

The Song Recommender System notebook contains:

- 38 notebook cells.
- 25 executed code cells.
- Zero recorded execution errors.
- Three clustering algorithms.
- Two dimensionality reduction methods.
- Ten evaluated rating prediction configurations.
- Successful final validation checks.
- Dataset SHA-256 checksums.

## Scope and Limitations

This repository documents undergraduate coursework
and its applied data mining extensions.

The Retail Return Risk notebook includes supervised
classification and comparative model evaluation.

The Horse Health Prediction notebook includes
group-aware data partitioning, multiclass classification,
hyperparameter optimization, and feature importance analysis.

The Time Series Forecasting notebook includes
chronological validation, temporal feature engineering,
regression modeling, hyperparameter optimization,
and forecast error analysis.

The Song Recommender System notebook includes
behavioral user profiling, clustering, dimensionality
reduction, collaborative rating prediction, cold-start
analysis, and computational performance evaluation.

Predictive performance remains limited. The results
do not establish external generalization or
production readiness.

Numerical convergence was verified for the final
SVM fits, but not independently for every previous
cross-validation fold.

No Kaggle leaderboard results are claimed.

## Dataset Attribution

The datasets originate from Kaggle competitions referenced
in the [Dataset Setup Guide](data/README.md).

Dataset ownership and usage rights remain with their
respective owners. Access and use are subject to the
applicable competition rules and dataset terms.

## Academic Context

This repository forms part of an individual academic portfolio
demonstrating practical experience in supervised learning,
unsupervised learning, time series forecasting, recommendation
systems, and reproducible machine learning experimentation.

It complements more advanced machine learning and software
engineering projects in the author's academic portfolio.
