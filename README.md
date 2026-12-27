# Forecasting BBRI monthly prices

[View notebook](Source%20Code%20-Stock%20Prices%20Prediction.ipynb) · [Presentation (PDF)](presentation.pdf) · [Portfolio](https://github.com/frzkstudio/portofolio)

How much can the previous month's average closing price tell us about the next month? This Python notebook uses linear regression to explore that question for BBRI.JK.

## From daily prices to a forecast

1. Fetch daily closing prices through `yfinance` for January 2019 through December 2022.
2. Average the closing prices within each month. Pair each monthly average with the previous month's value.
3. Fit a linear regression and compare predictions with observed prices using mean absolute error and root mean squared error.

## Reading the evaluation

The original training slice excludes the final 10 rows, while the evaluation slice includes the final 12. That puts two months in both sets. For an independent evaluation, reserve the same final 12 rows before fitting and recalculate both errors.

The notebook retrieves data at runtime.
