# Linear Regression for Price Prediction

A notebook that trains a scikit-learn linear regression model to predict the dataset’s `price` column.

## Problem

Estimate a continuous price using the available predictors and evaluate the model on held-out data.

## Tech stack

Python, Jupyter, pandas, NumPy, scikit-learn, Matplotlib, seaborn, Joblib

## Features

Explore the dataset, preprocess features, train a baseline, evaluate predictions, and export a model artifact.

## Approach

The notebook uses `LinearRegression` and evaluates with mean squared error and R².

## Run locally

Clone the repository and create a virtual environment.

```bash
git clone https://github.com/Sunkara-saivardhan/linear-regressiom.git
cd linear-regressiom
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas numpy scikit-learn matplotlib seaborn joblib
python -m jupyterlab
```

Open `linear regression.ipynb`. The training CSV is supplied separately and the notebook expects a local path. Point the data-loading cell in your working copy at the CSV before running the cells in order.

## Project structure

`linear regression.ipynb` contains preprocessing and training. `model.pkl` is the saved artifact.

## Screenshot

<!-- Add a screenshot in docs/ or assets/ and link it here. -->

_Actual versus predicted price plot to be added._
