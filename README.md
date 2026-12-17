# Predicting stock returns and trading ranges

DS 4420 · Fall 2026 · Carson Mitteness, Abhinav Thati, and Yipeng Wang

We predict next-day returns and trading ranges for 10 U.S. stocks using Yahoo Finance data from 2010 to 2026. We measure range as `(high - low) / close`.

## How to run

Run these commands from the project folder using Python 3.12.

```bash
python -m pip install jupyterlab ipykernel numpy==1.26.4 pandas==3.0.0 matplotlib==3.10.8 \
    statsmodels==0.14.6 yfinance==1.8.0 tensorflow==2.16.2 keras==3.7.0
jupyter lab
```

Open either notebook and select **Run All**. Both notebooks download data automatically and require internet access.

- [YFinance.ipynb](YFinance.ipynb) compares autoregression and a neural network for returns (Section 7) and trading ranges (Section 8).
- [bayesian.ipynb](bayesian.ipynb) uses Bayesian regression to predict trading ranges. The last table shows results by stock.

## Results

On the 2024–2026 test set, neither return model beat a zero-return forecast on average. All three models beat the 20-day moving average for trading range. The neural network reduced mean squared error by 17.6% on average across stocks.
