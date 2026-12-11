# Used Vehicle Price Prediction

## Project Overview

This project investigates the use of supervised machine learning to predict the advertised prices of used vehicles. Using vehicle characteristics such as age, mileage, manufacturer and condition, three regression algorithms were developed and compared.

## Dataset

The dataset used is the **Craigslist Cars & Trucks Dataset**, created by Austin Reese and obtained from Kaggle.

Dataset source: https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data

The original dataset contained 154,006 records and 41 attributes. Following data cleaning, it contained 148,215 records and 23 attributes.

## Machine Learning Models

The following regression algorithms were implemented and evaluated:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Random Forest Regression achieved the best results, with an MAE of $4,670.04, RMSE of $9,602.90 and R² of 0.7549.

## Requirements

The notebook was developed using Google Colab and Python. It uses the following libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## How to Run

1. Download the notebook (`.ipynb`) from this repository.
2. Download the `vehicles.csv` dataset from the Kaggle source linked above.
3. Open [Google Colab](https://colab.research.google.com/).
4. Upload the downloaded notebook.
5. Upload the dataset when prompted by the notebook.
6. Run the notebook cells in order.
