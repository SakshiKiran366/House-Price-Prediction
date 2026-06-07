# House-Price-Prediction
House Price Prediction using Machine Learning with Linear Regression, Decision Tree, and Random Forest.
# House Price Prediction using Machine Learning

## Project Overview

This project predicts house sale prices using machine learning techniques on the Kaggle House Prices dataset. The objective is to compare multiple regression algorithms and identify the best-performing model.

## Dataset

Dataset: House Prices - Advanced Regression Techniques

Source:
https://www.kaggle.com/c/house-prices-advanced-regression-techniques

## Project Steps

### Step 1: Data Loading and Preprocessing

* Loaded the dataset using Pandas
* Checked and handled missing values
* Encoded categorical variables using Label Encoding
* Split data into training and testing sets (80/20)

### Step 2: Feature Engineering

* Performed correlation analysis
* Selected features strongly correlated with SalePrice
* Removed less relevant features

### Step 3: Model Training

The following regression models were trained:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

### Step 4: Model Evaluation

| Model             | MAE      | RMSE     | R² Score |
| ----------------- | -------- | -------- | -------- |
| Linear Regression | 22099.63 | 34996.42 | 0.8403   |
| Decision Tree     | 27118.73 | 41675.76 | 0.7736   |
| Random Forest     | 17800.48 | 28500.69 | 0.8941   |

### Best Model

Random Forest Regressor achieved the best performance with:

* Lowest MAE
* Lowest RMSE
* Highest R² Score

### Conclusion

Random Forest Regressor was selected as the final model because it produced the most accurate predictions and explained approximately 89.4% of the variation in house prices.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* Google Colab

## Author

Sakshi Kiran
