# Real-Estate-Price-Analysis-Prediction
A Data Mining Group project from Fall 2026 Semester. We built and evaluated 4 machine-learning regression models (Linear, Ridge, Random Forest, and Gradient Boosting) in order to predict residential home sale prices and identifying key value drivers using 21,613 housing records from King County, Washington (May 2014 – May 2015).

## Project Overview
Traditional real estate valuations often fail to capture non-linear market dynamics, such as the compounding value of waterfront views, construction grade, and localized ZIP code premiums. This project builds and evaluates four regression algorithms to accurately estimate market values and quantify feature importance.

## Group Presentation Video
https://youtu.be/yeiNKSZ5nZg?si=jjoUEtIc72-kEtD2 

## Dataset
* **Source:** [King County House Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction)
* **Size:** 21,613 records, 21 original attributes (no missing values)
* **Target Variable:** `price` (USD)

## Data Preprocessing & Feature Engineering
* **Outlier Removal:** Removed 1 extreme outlier (33-bedroom listing).
* **Feature Engineering:** Created home age at sale, converted `yr_renovated` into a binary renovation flag, and one-hot encoded ZIP codes — yielding **89 predictor variables**.
* **Validation:** 80/20 train/test split (`17,289` train / `4,323` test) with a fixed random seed. Numerical features were standardized for linear models.

## Model Performance (Test Set)

| Model | R² | RMSE | MAE |
| :--- | :---: | :---: | :---: |
| **Gradient Boosting** | **0.8731** | **$138,034** | $74,041 |
| Random Forest | 0.8588 | $145,582 | **$71,810** |
| Multiple Linear Regression | 0.8109 | $168,457 | $98,194 |
| Ridge Regression | 0.8103 | $168,751 | $98,297 |


## Key Findings
* **Preprocessing drove ~2/3 of the improvement:** Lifting the original Kaggle notebook baseline linear model ($R^2 \approx 0.69$) to $0.81$ purely through outlier removal and feature engineering.
* **Tree ensembles outperform linear models:** Gradient Boosting increased $R^2$ by 6.2 percentage points, cut RMSE by over $30,400, and eliminated 14 invalid negative price predictions made by linear models.
* **Top Price Drivers:** Living area (~33%), construction grade (~28%), and latitude (~14%) account for ~75% of the model's predictive signal.

## How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/miracle4ever/Real-Estate-Price-Analysis-Prediction.git]
