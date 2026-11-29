**Sustainability Demand Forecasting**
# Sustainability Demand Forecasting & Q1 Cooling Load Optimization

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

An end-to-end time-series forecasting and scenario-planning pipeline built to forecast **13 weeks (Q1)** of facility demand across **15 Mumbai commercial/industrial sites** and **4 utility streams** (`Energy_kWh`, `Water_kL`, `Diesel_Liters`, and `Emissions_kgCO2e`).

---

## Business Problem
Facility planners previously relied on flat prior-year figures plus manual buffers, leaving operations exposed during Mumbai's late-Q1 transition into peak summer cooling load (March–June). This project transforms ~400,000 rows of noisy, multi-meter facility telemetry into a clean, bottom-up reconciled 13-week forecast with prediction intervals, site emission reduction targets, and tariff shock simulations.

---

## Key Engineering & Modeling Pipeline

1. **Data Ingestion & Anomaly Resolution**
   * **Meter Swap Unification:** Resolved mid-year meter replacements (`_M1` $\rightarrow$ `_M2`) across 5 sites into canonical `(site_id, resource_type)` segments.
   * **Invoice Deduplication:** Eliminated duplicated monthly billing records (~2.5% inflation) prior to weekly aggregation.
   * **Imputation & Outlier Clipping:** Imputed sparse diesel generator logs (~15% missingness) using time-aware rolling medians and capped sensor spikes at $Q_3 + 3 \times \text{IQR}$.
2. **Weekly Aggregation & STL Decomposition**
   * Aggregated hourly telemetry into aligned 52-week (`W-MON`) series per segment and decomposed trend, monthly operational cycles, and Indian holiday effects (**Holi** and **Diwali**).
3. **Multi-Model Benchmarking & Rolling-Origin Backtesting**
   * Evaluated **Seasonal Naive (4-week baseline)**, **Holt-Winters ETS**, **Prophet** (with Holi/Diwali holiday windows and Mumbai summer cooling regressors), and **LightGBM** (recursive multi-step forecasting with lags `1, 2, 4` and rolling window statistics).
   * Selected the optimal model per segment via 3-fold rolling-origin cross-validation using **MAPE** and **Forecast Bias**.
4. **Uncertainty Quantification, Reconciliation & Tariff Scenarios**
   * Produced **80% and 95% prediction intervals** (`pi_80_low/high`, `pi_95_low/high`).
   * Applied **Bottom-Up Hierarchical Reconciliation** so all 60 segment forecasts sum identically to site-level and portfolio-level totals.
   * Simulated a **+15% Peak Electricity Tariff Hike** ($\epsilon = -0.25$) paired with a **5% renewable rebate shift** (-8.75% net grid demand).

---

## Visual Outputs & Results

### 1. STL Decomposition & Holiday Overlay
Decomposes weekly facility consumption into long-term trend, 4-week operational seasonality, and residuals while highlighting **Holi** and **Diwali** demand shifts.

![STL Decomposition Sample](stl_decomposition_sample.png)

### 2. Rolling-Origin Backtest Performance
Compares hold-out **MAPE** across utility streams and shows winning model selection across all 60 segments—beating the Seasonal Naive baseline on **$\ge 70\%$ of segments** while keeping overall hold-out MAPE **below 15%**.

![Backtest Summary Charts](backtest_summary_charts.png)

---

## Repository Deliverables

| File | Description |
| :--- | :--- |
| `01_sustainability_forecasting.ipynb` | Complete Google Colab notebook containing data cleaning, STL decomposition, 4-model backtesting, reconciliation, and scenario modeling. |
| `q1_13week_forecast_reconciled.csv` | Reconciled 13-week point forecasts with 80% and 95% prediction intervals for all 60 `(site_id, resource_type)` segments. |
| `site_intervention_planning_table.csv` | Site-level Q1 energy/emission rankings, priority retrofit tiers (Tier 1–3), and tariff shock CO2e savings. |
| `stl_decomposition_sample.png` | Trend, seasonal, and residual decomposition chart with Indian holiday markers. |
| `backtest_summary_charts.png` | Rolling-origin cross-validation MAPE comparison and winning model distribution across segments. |
| `Q1_Sustainability_Planning_Memo.pdf` | Two-page executive planning memo summarizing key findings, site targets, and forecast reliability limits. |

---

## Forecast Reliability & Limitations
* **Late-Q1 Heatwave Transition (Weeks 10–13):** With 12 months of historical data, models observe a single annual cycle; early March heatwaves can push chiller demand toward the **95% upper prediction interval (`pi_95_high`)**.
* **Event-Driven Diesel Logs:** Backup diesel generator consumption responds to sporadic grid outages rather than smooth seasonality, resulting in wider prediction intervals than electricity or water segments.
* **Lunar Holiday Calendar Shift:** Because Holi shifts by ~11 days annually on the Gregorian calendar, interactions between holiday facility shutdowns and late-March temperatures carry higher structural variance.
