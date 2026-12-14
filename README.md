# Fremont Bridge Crossing Analysis & Forecasting — Kovai.co Campus Drive

End-to-end exploratory data analysis (**Task 1**) and leak-free daily time-series forecasting (**Task 2**) on the **City of Seattle Open Data — Fremont Bridge Combined Bicycle and Scooter Counter** dataset (`2023-01-01` to `2026-11-30`).

## Repository Structure

```text
kovai.co/
├── README.md
├── original_dataset/
│   └── Fremont_Bridge_-_Combined_Bicycle_and_Scooter_Counter_20261214.csv
├── task1/
│   ├── Task_1_EDA.ipynb
│   ├── README.md
│   ├── requirements.txt
│   ├── data/                  # filtered_dataset.csv, cleaned_hourly_data.csv, daily_data.csv
│   ├── outputs/
│   │   ├── figures/           # 16 PNG charts (220 DPI)
│   │   └── summaries/         # 8 statistical & quality summary CSVs
│   └── reports/               # Task_1_Insights_Report.pdf (2 pages) & .docx
└── task2/
    ├── Task_2_Forecasting.ipynb
    ├── README.md
    ├── requirements.txt
    ├── data/                  # forecasting_dataset.csv (Date, Total)
    ├── models/                # best_model.pkl (retrained SARIMA artifact)
    ├── outputs/
    │   ├── evaluation/        # validation_metrics.csv, test_metrics.csv, model_comparison.csv, backtest_predictions.csv, best_model_parameters.json
    │   ├── figures/           # 14 PNG charts (220 DPI)
    │   └── forecasts/         # final_7_day_forecast.csv, seasonal_naive_forecast.csv
    └── reports/               # Task_2_Technical_Report.pdf (2 pages) & .docx
```

## Task Summaries & Key Results

### Task 1 — Exploratory Data Analysis & Statistical Audit
- **Scope:** `34,320` hourly records across `1,430` calendar days (`2023-01-01` to `2026-11-30`), totaling `4,049,727.5` crossings.
- **Data Quality & Imputation:** `0` absent timestamps, `0` duplicates, `4` DST spring-forward `02:00 AM` placeholders flagged and excluded from hourly averages, and `11` genuine missing hours (`2023-04-18 00:00–10:00`) imputed via prior 4-week same-weekday/hour median (`0.02313%` of total crossings).
- **Key Findings:**
  - **Growth (Jan–Nov comparable):** `+36.80%` cumulative growth (`2,588.5/day` in 2023 to `3,541.2/day` in 2026).
  - **Seasonality (2023–2025):** Summer (`3,644.9/day`) is `2.37x` Winter (`1,535.5/day`), peaking in Jul (`3,768.3/day`).
  - **Weekly & Hourly:** Weekdays (`3,148.6/day`) exceed weekends (`2,041.7/day`, `+54.2%`) with bimodal weekday peaks (`08:00` and `17:00`) vs. a `14:00` weekend crest.
  - **Sidewalk Share:** `West_Sidewalk` leads 4-year volume (`52.9%`) vs. `East_Sidewalk` (`47.1%`), with East overtaking West in 2025–2026.

### Task 2 — Daily Time Series Forecasting (`2026-12-01` to `2026-12-07`)
- **Methodology:** Univariate `Total` crossings only (`1,430` days); strictly chronological splits — Train (`2023-01-01..2026-08-31`), Validation (`2026-09-01..2026-10-31`, 8 walk-forward windows), Independent Test (`2026-11-01..2026-11-30`, 4 walk-forward windows).
- **Selected Model:** **`SARIMA(1,1,1)(1,1,1,7)`**
  - **Validation MAE:** **`511.66`** (`+31.13%` vs. Seasonal Naive `742.91`).
  - **Independent Test MAE:** **`977.48`** (`+22.32%` vs. Seasonal Naive `1,258.29`).
- **7-Day Forecast (`2026-12-01`–`2026-12-07`):** **`12,228.0`** total predicted crossings (`1,746.9/day` avg), ranging from **`2,376`** (Tue Dec 1) to **`722`** (Sun Dec 6), avoiding Seasonal Naive's Thanksgiving-week echo (`10,772.0` total).
- *(Note: Prophet `1.1.6` failed in the local Windows sandbox due to a `cmdstanpy` `[WinError 623]` DLL relocation error and is documented in [task2/README.md](task2/README.md).)*

## Quick Reproduction (Python 3.12)

```bash
# Task 1
cd task1
pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace Task_1_EDA.ipynb

# Task 2
cd ../task2
pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace Task_2_Forecasting.ipynb
```

## Data Source
City of Seattle Open Data — *Fremont Bridge Combined Bicycle and Scooter Counter*: https://cos-data.seattle.gov/d/65db-xm6k
