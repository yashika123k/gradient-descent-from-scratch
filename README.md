# Gradient Descent from Scratch: House Price Prediction

Linear regression trained with a hand-written gradient descent, using NumPy and pandas.

## Overview
- **Simple linear regression:** predicts `price` from `area`
- **Multiple linear regression:** predicts `price` from `area` and `bedrooms`, in matrix form

## Dataset
`Housing.csv`: 545 rows and 13 columns, including price, area, bedrooms, bathrooms, stories, parking and furnishing status. Place it in the same folder as the notebook.

## Workflow
1. Explore the data
2. Encode yes/no and categorical columns
3. Standardise the data
4. Implement the cost function and gradient descent
5. Plot cost against iterations

## Results
| Model | Features | Final cost (standardised units) |
|---|---|---|
| Simple | `area` | about 0.7 (MSE) |
| Multiple | `area`, `bedrooms` | about 0.314 (half MSE) |

The two costs use different formulas. Doubling the second gives an MSE of about 0.63, compared with about 0.7 for `area` alone.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Gradient_Descent.ipynb
```
In Google Colab, open the notebook and upload `Housing.csv` from the Files panel.

## Limitations and next steps
- No train/test split yet, so performance on unseen data is unknown
- Add R² and RMSE
- Compare with scikit-learn's `LinearRegression`

## Author
Yashika
