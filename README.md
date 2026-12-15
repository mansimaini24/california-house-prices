# Predicting California house prices

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mansimaini24/california-house-prices/blob/main/california_house_prices.ipynb)

What drives the median house value in a California district? This project explores the data and fits a linear regression to predict it.

## Data
California Housing dataset from the 1990 US census, built into scikit-learn: 20,640 districts with median income, house age, rooms, bedrooms, population, occupancy, latitude and longitude. The target is median house value in units of $100,000.

## Approach
1. Explored distributions, correlations and the link between income and house value.
2. Removed outliers with the IQR rule, leaving 15,348 districts.
3. Split the data 80/20 into training and test sets and scaled the features.
4. Compared a linear regression with a simple baseline that always predicts the median.

## Results
| Model | Test MSE |
|---|---|
| Baseline (median) | 0.86 |
| Linear regression | 0.31 |

The model cuts the baseline's error by about 64%. Median income has the strongest positive effect, and location (latitude and longitude) matters a lot: values fall moving north and inland.

## Limits
The IQR step also removes the most expensive districts, so the model is weaker for high-end areas. A tree-based model would likely capture location better.

## How to run
Click "Open in Colab" above and choose Runtime, Run all. Or locally: `pip install -r requirements.txt`, then open `california_house_prices.ipynb`.

## Credits
Built for the Analytics with Python course at Ram Lal Anand College, University of Delhi (Nov 2024).
