# Tugas-Peramalan-Time-Series

# Time Series Forecasting: Hobby, Toy & Game Stores Sales

This is my individual assignment for Sains Manajemen, where I forecast monthly US retail sales for hobby, toy, and game stores using both classical statistical methods and soft computing models.

## Dataset

I used the FRED series **MRTSSM45112USN**, US Retail Sales for Hobby, Toy & Game Stores, available publicly here: https://fred.stlouisfed.org/series/MRTSSM45112USN

It's monthly data from January 1992 to September 2026 (417 observations, no missing values), with a clear rising trend and a strong recurring December holiday peak. I picked this dataset because it ties directly into a managerial decision: how a toy/game retailer should plan holiday inventory buying and seasonal staffing.

The data is split chronologically: the first 80% (January 1992 to September 2019, 333 months) is training data, and the last 20% (October 2019 to September 2026, 84 months) is the test set. No shuffling, and every parameter or hyperparameter was chosen using training data only.

## Methods

I evaluated all of these on the same train/test split so the comparison stays fair:

- **Classical baselines:** naive (last value), seasonal naive, moving average (window justified), simple exponential smoothing, Holt, Holt-Winters, and linear trend regression
- **ARIMA/SARIMA:** Box-Jenkins identification with ADF/KPSS stationarity tests, ACF/PACF-based order selection, AICc comparison, and Ljung-Box residual diagnostics
- **MLP:** a sliding-window feedforward network, trained 3 times with different seeds
- **GRU:** the same sliding-window setup, also trained 3 times with different seeds

Every neural network run reports the mean error across its 3 seeds, along with training loss curves.

## Repository structure

```
data/
  dataset.csv        # the raw data, downloaded from FRED
notebooks/
  forecasting_mrtssm45112usn.ipynb   # the full, reproducible analysis
report/
  Laporan_NIM_Nama.pdf   # the final written report with managerial interpretation
```

## Reproducing this

The notebook runs start to finish with no manual steps and reproduces every number in the report. Open it in Jupyter or VS Code and run all cells.

## AI use declaration

I used Claude Code to help implement the code for each modeling stage. I directed the methodology, checked that every step followed the assignment's data rules, and made the final decisions on model choice and interpretation. The full declaration is in the report.
