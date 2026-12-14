# House Price Prediction

This notebook estimates the median home value for California census block groups with a LightGBM regression model. The target is the block group's median value in units of US$100,000.

## Dataset and workflow

1. Load the California Housing dataset using scikit-learn's `fetch_california_housing(as_frame=True)`.
2. Separate `MedHouseVal` from the eight input features. They describe median income, housing age, average rooms and bedrooms, population, occupancy, and geographic coordinates.
3. Use an 80/20 train/test split with `random_state=42`.
4. Fit `LGBMRegressor` with 300 estimators, a learning rate of 0.05, and a maximum depth of 6. Evaluate predictions on the test split and inspect the model's feature importances.

## Recorded test results

| Metric | Value |
| --- | ---: |
| Mean absolute error | 0.3067 |
| Mean squared error | 0.2129 |
| Root mean squared error | 0.4614 |
| R² | 0.8376 |

The reported mean absolute error corresponds to about US$30,670 in the dataset's original dollar units.

## Run

Follow the [repository setup](../README.md#run-the-notebooks), then open [main.ipynb](main.ipynb) and run all cells. The first dataset download requires internet access.
