<div align="center">

# 🌱 Cotton Price Forecasting — Amreli & Rajkot, Gujarat

**Can statistical, machine-learning or deep-learning models beat "today = yesterday" for daily cotton prices?**
15 years of daily APMC prices, 12 forecasting models, two test periods, scored only on days with a real market quote.

[![Notebook](https://img.shields.io/badge/Main_notebook-Open-00d4ff?style=for-the-badge&logo=jupyter&logoColor=white)](notebooks/Cotton_Amreli_main_analysis_v12.ipynb)
[![Results](https://img.shields.io/badge/Results-CSV-00ff88?style=for-the-badge&logo=databricks&logoColor=white)](results/amreli_model_comparison_all.csv)

![Python](https://img.shields.io/badge/Python_3.11+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

<img src="results/figures/rmse_one_step.png" width="760" alt="One-step RMSE of every model on the Amreli test window, both splits">

</div>

📑 **[The results in 10 slides (PDF)](docs/Cotton-price-forecasting-Amreli.pdf)**

---

## 📊 Key results

| | Result |
|---|---|
| 🔗 **Market linkage** | Amreli and Rajkot are cointegrated (Johansen trace 111.5 vs 20.26), long-run elasticity **0.95**, price gaps halve within about a week, Granger causality both ways |
| 🌪️ **Next day, turbulent period** (70:30 test, Jul 2021–2025) | **All 12 models** beat "today = yesterday" significantly, by 8.2–11.9 %; best MLP ₹256.9 vs naive ₹291.7 |
| 🌤️ **Next day, calm period** (80:20 test, 2023–2025) | Only **XGBoost** beats the naive forecast significantly (₹114.4 vs ₹119.8, p = 0.007); the VECM is 1.9 % better, not significant |
| 📅 **Years ahead** | **SARIMA, SARIMAX and VECM** beat the flat benchmark in both splits; MLP and XGBoost go from best (80:20) to worst (70:30), GRU is poor in both |
| 🛢️ **Crude oil** | Does not improve the price forecast (no change next day, ₹0.4–1.9 worse over years), but significantly raises volatility (GARCH-X, LR p < 0.001 in both splits) |
| 📅 Data | 5,479 days, 1 Jan 2011 – 31 Dec 2025; 63.7 % of Amreli and 56.9 % of Rajkot days are original quotes |

> No model wins in both test periods. For a stable daily forecaster, use a VECM (with Rajkot) or SARIMA; add XGBoost or an averaged MLP for next-day forecasts, and GARCH-X for price risk.

## 🔍 What makes it different

- **Scored only on real market days** — 36 % of Amreli days are filled (Sundays, gaps). A filled "actual" is an average of past prices, which flatters every model: in the calm period, scored on all days every model looks 9–12 % better than naive; scored on original quotes, only XGBoost is significantly better.
- **No look-ahead anywhere** — gap fills use past prices only (checked row by row); lags, cointegration ranks, ARIMA orders, scalers and early stopping are chosen on training data; crude oil enters with a one-day lag and is held flat in multi-step forecasts.
- **A fixed reference, not a test-set winner** — Diebold–Mariano tests compare every model with the VECM (chosen by the decision tree before testing) and with the naive forecast.
- **Matching Johansen test** — the constant is restricted to the long-run relation, as in the VECM (`deterministic='ci'`), with MacKinnon–Haug–Michelis (1999) critical values.
- **Honest neural networks** — deterministic TensorFlow ops, five seeds per network, and the seed-to-seed spread saved in `results/dl_seed_spread.csv`.

## 🛰️ Data

**AGMARKNET** daily modal cotton prices (₹/quintal) for **Amreli** and **Rajkot** APMCs, via the CEDA Ashoka agmarknet portal · **WTI crude oil futures** (Investing.com) × **USD–INR** (FRED `DEXINUS`) → ₹/barrel

## 📈 Figures

| Price trends | Multi-step RMSE | Actual vs predicted (multi-step, 80:20) |
|---|---|---|
| <img src="results/figures/price_trends.png" width="280"> | <img src="results/figures/rmse_multi_step.png" width="280"> | <img src="results/figures/actual_vs_predicted_weekly_multi-step_80-20.png" width="280"> |

## 📊 Power BI dashboard

A three-page interactive report (market overview, forecast accuracy, season explorer) built on the same data and results: [`powerbi/`](powerbi/).

<img src="powerbi/screenshots/market_overview.jpg" width="760" alt="Power BI market overview page for Amreli and Rajkot cotton prices">

## 🚀 Run it yourself

```bash
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
```

| Want to… | Do this |
|---|---|
| Reproduce every result | Add the crude-oil file (below) to `data/processed/`, open `notebooks/Cotton_Amreli_main_analysis_v12.ipynb`, **Kernel → Restart and Run All** |
| Two-market version (ML/DL also get Rajkot) | Run `notebooks/Cotton_two_market_VAR_VECM_ML_DL_supplementary.ipynb` (cotton data only) |
| Redraw the summary charts only | Run `notebooks/Cotton_results_figures.ipynb` (reads the saved CSVs, no model fitting) |

The crude-oil files are not in Git, because Investing.com does not allow redistribution. To rebuild `data/processed/Crude_Oil_WTI_INR_per_barrel_2011-2025.csv`: download **WTI Crude Oil Futures – Historical Data** (daily, 2011–2025) from Investing.com, multiply each day's `Price`, `Open`, `High` and `Low` by the FRED `DEXINUS` USD–INR rate (last published rate on weekends and US holidays), and add `USD_INR` and `Price_USD` (original USD price) columns; dates as DD-MM-YYYY. The notebook finds the file anywhere inside the project folder.

<details>
<summary><b>Data coverage and gap filling</b></summary>

| Source of the daily value | Amreli (%) | Rajkot (%) |
|---|---:|---:|
| Original market quote | 63.7 | 56.9 |
| Sunday fill (mean of previous 7 non-Sunday prices) | 14.3 | 14.3 |
| Rolling-window fill (mean of previous 7 original quotes) | 14.6 | 13.9 |
| Neighbour market (Junagadh for Amreli, Jamnagar for Rajkot) | 7.1 | 14.7 |
| Own sub-market | 0.3 | 0.1 |

Every fill uses earlier prices only. The `Amreli Source` and `Rajkot Source` columns of `data/raw/Cotton_Daily_Prices_Amreli_Rajkot_2011-2025.csv` mark each day; only `Original` days are scored. Rajkot sums to 99.9 % because of rounding.

</details>

<details>
<summary><b>Models</b></summary>

| Family | Models | Inputs |
|---|---|---|
| System | VAR (levels), VAR (differences), **VECM** | Amreli + Rajkot log prices |
| Univariate | ARIMA, SARIMA (m = 7), ARIMAX, SARIMAX | Amreli; X-models add previous-day log crude |
| Volatility | ARCH(1), GARCH(1,1), ARCH-X, GARCH-X | ARIMA residuals; X-models add lagged squared crude change |
| ML | Linear Regression, Ridge (time-series CV), XGBoost (early stopping) | 14 lagged returns, gap from 30-day mean, weekday, month |
| DL | MLP (64-32-1), GRU (32-16-1, 30-day window) | Same features / return window; 5 seeds averaged |

Model choice for the system follows the flowchart: both series I(1) (ADF, PP, KPSS majority) → Johansen rank 1 → VECM.

</details>

<details>
<summary><b>Evaluation</b></summary>

- **Splits:** 80:20 (test 1 Jan 2023 – 31 Dec 2025, 670 scored days) and 70:30 (test 2 Jul 2021 – 31 Dec 2025, 1,061 scored days).
- **One-step:** parameters frozen at the end of training, each day forecast from actual data up to the day before; benchmark = yesterday's price.
- **Multi-step:** whole test window from the last training day; ML/DL feed back their own forecasts; benchmark = last training price held flat.
- **Metrics:** RMSE, MAE, MAPE on ₹/quintal; RMSE over all days is reported alongside.
- **Tests:** Diebold–Mariano (squared error, HAC) vs the VECM and vs the naive forecast, one-step only.

</details>

<details>
<summary><b>Every result file</b></summary>

- `results/amreli_model_comparison_all.csv` — every model × split × horizon: RMSE, MAE, MAPE, RMSE/naive, all-days RMSE, DM p-values
- `results/amreli_rmse_summary_by_family.csv` — the same RMSEs grouped by family, with the gap to the VECM
- `results/amreli_test_predictions.csv` — every model's daily test-window forecast, with an `original_quote` flag
- `results/dl_seed_spread.csv` — MLP and GRU RMSE for each of the five seeds
- `results/dickey_fuller_results.csv` — DF / ADF tests on prices and log prices
- `results/two_market/` — supplementary notebook: stationarity, Johansen and two-market model comparison
- `results/figures/` — actual vs predicted charts (weekly means and last 90 days), plus the price-trend and RMSE charts from `Cotton_results_figures.ipynb`

</details>

<details>
<summary><b>Folder layout</b></summary>

```
notebooks/      main analysis (all models, Amreli), the supplementary two-market notebook, and the summary-figures notebook
data/raw/       daily cotton prices, Amreli and Rajkot (crude-oil files kept local, see above)
results/        tables (CSV) and charts written by the notebooks
```

</details>

## ⚠️ Limitations

Filled days are no longer scored but are still used as inputs and in training. On the 70:30 training window Amreli tests as I(0), which would point to an ARDL model that was not estimated; the VECM is kept as the common reference. Models are not refitted inside the test window, and arrivals, MCX futures and world cotton prices are not used. Multi-step ML/DL forecasts remain unstable even when averaged over five seeds.

## 👥 Team

Group project, Market Analytics · M.Sc. Agriculture Analytics (DAU · AAU · IIRS-ISRO)

| Member | Links |
|---|---|
| **Sathwik Ramaka** | [LinkedIn](https://www.linkedin.com/in/sathwikramaka/) · [GitHub](https://github.com/sathwikramaka) |
| **Kadiri Yaswanthi** | [LinkedIn](https://www.linkedin.com/in/kadiri-yaswanthi-9a632b204/) · [GitHub](https://github.com/YASWANTHI2410) |
| **Yash** | [LinkedIn](https://www.linkedin.com/in/daslaniya-yash-648814290/) · - |

<sub>MIT licence</sub>
