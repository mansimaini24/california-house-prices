# Predicting California house prices

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mansimaini24/california-house-prices/blob/main/california_house_prices.ipynb)

What drives the median house value in a California district? This project explores the data and fits a linear regression to predict it.

## Data
California Housing dataset from the 1990 US census, built into scikit-learn: 20,640 districts with median income, house age, rooms, bedrooms, population, occupancy, latitude and longitude. The target is median house value in units of $100,000.

## Approach
1. Explored distributions, correlations and the link between income and house value.
2. Removed outliers with the IQR rule, leaving 16,232 districts.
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

## Two versions of the code
- [`original/california_housing_course_version.ipynb`](original/california_housing_course_version.ipynb) is the notebook I submitted for the course, with its outputs saved. The results above come from it (baseline MSE 0.862, model MSE 0.315).
- [`california_house_prices.ipynb`](california_house_prices.ipynb) is a cleaned-up version I wrote later. It fixes these problems in the original:
  1. The scaler was fitted on all the data before the train/test split, so the test set leaked into training. It is now fitted on the training set only.
  2. The chart's equation used a typed-in intercept (1.92) and the R² score as if it were a slope. The chart now plots predicted against actual values instead.
  3. Outliers were removed one column at a time, so each pass changed the quartiles used for the next column. They are now removed in a single pass over all columns, so this version keeps a slightly different number of districts and its error figures may differ a little.
  4. The conclusion read the negative latitude coefficient as "further south". A negative latitude coefficient means values fall moving north.

## How to run
Click "Open in Colab" above and choose Runtime, Run all. Or locally: `pip install -r requirements.txt`, then open `california_house_prices.ipynb`.

## Credits
Built for the Analytics with Python course at Ram Lal Anand College, University of Delhi (Nov 2024).
