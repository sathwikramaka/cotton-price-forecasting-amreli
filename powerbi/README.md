# Cotton Market Intelligence — Power BI dashboard

A three-page interactive Power BI report built on this repository's data and results, saved as a
[Power BI Project](https://learn.microsoft.com/power-bi/developer/projects/projects-overview) (`.pbip`):
the semantic model is plain-text TMDL and every page and visual is a JSON file, so changes show up in Git diffs.

| Market overview | Forecast accuracy | Season explorer |
|---|---|---|
| <img src="screenshots/market_overview.jpg" width="300" alt="Market overview page: price KPIs, monthly price trend for Amreli and Rajkot, seasonal pattern, price gap and variability"> | <img src="screenshots/forecast_accuracy.jpg" width="300" alt="Forecast accuracy page: gain over the naive forecast by model, leaderboard and actual vs forecast line"> | <img src="screenshots/season_explorer.jpg" width="300" alt="Season explorer page: heat-map matrix of average price by season and month, with average price by season"> |

## What it shows

- **Market overview** — latest and peak price, change vs last year (▲/▼), price variability, share of days with a real market quote; monthly prices for both markets, the seasonal pattern (October is 4.7% below the season average, August 6.5% above), the Amreli−Rajkot gap and yearly variability.
- **Forecast accuracy** — pick a test split and a horizon: gain over the naive "today = yesterday" forecast for all 12 models, a leaderboard with RMSE and Diebold–Mariano p-values, and actual vs forecast for any model.
- **Season explorer** — a heat-map matrix of average price by marketing season (Oct–Sep) and month, with average price by season.

Interaction: page navigation buttons, season / market / year-range filters, cross-filtering between visuals and tooltips with the price gap and data coverage.

## Open it

1. Clone the repository (or download `powerbi/`) and open `CottonMarket.pbip` in Power BI Desktop.
2. Click **Refresh**. The data loads straight from this repository on GitHub, so it works on any computer; choose **Anonymous** if Power BI asks how to connect.
3. To work offline, run `cotton_powerbi_data_prep.ipynb` (it writes the tables to `data/`; the RMSE it recomputes matches `results/amreli_model_comparison_all.csv`), then set **Transform data → Edit parameters → DataFolder** to your local `powerbi\data\` folder, ending with a backslash.

## Model

`fact_price` (day × market) and `fact_forecast` (test day × model) with `dim_date` (cotton season, month order Oct → Sep), `dim_market`, `dim_model`, `dim_split` and `dim_horizon`; measures live in `_Measures`. Forecasts are scored only on days with an original market quote, as in the main analysis.
