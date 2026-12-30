# Cryptocurrency Price Prediction – Fundamentals of Data Analytics

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HaniOwji/fundamentals-of-data-analytics-coursework/blob/main/fundamentals-of-data-analytics.ipynb)

University coursework for the Fundamentals of Data Analytics module. The project predicts the **next day's closing price of Bitcoin** from daily price data, and prepares Ethereum data in the same way.

## What the notebook does
1. **Exploration**: 1,151 daily Bitcoin rows (open, high, low, close, volume). It covers missing values, a correlation heatmap and the price over time.
2. **Preprocessing**: date parsing and sorting, removal of the constant currency column, and the target defined as the next day's close.
3. **Feature engineering**: price change, daily spread (high − low) and daily change (close − open).
4. **Scaling**: `StandardScaler`.
5. **Feature selection**: correlation filter, recursive feature elimination (RFE) with a random forest, and Lasso.
6. **Models**: random forest, linear regression and k-nearest neighbours.

## Results (Bitcoin, test set)
| Model | RMSE (USD) |
|---|---|
| Linear regression | 1,359 |
| Random forest | 1,538 |
| KNN (k = 5) | 1,812 |

Linear regression did best. The next day's close is almost a linear function of today's prices (correlation 0.99), so a simple model is enough.

## Limitations
- The train/test split is random. For time-series data, a split by date (train on the past, test on the future) would give a more realistic error.
- The best way to judge the models is against a naive baseline ("tomorrow = today"). Adding that comparison is the next step.

## How to run
The notebook is written for Google Colab.
1. Click **Open in Colab** above.
2. Upload `Bitcoin.csv` and `ethereum.csv` to `/content/`. Daily price exports with Date, Open, High, Low, Close and Volume columns work.
3. Run all cells.

The datasets are not included in this repository.

## Requirements
See `requirements.txt`.

## License
MIT
