# Fremont Bridge Crossing Patterns — Task 1 (EDA & Statistical Analysis)

## Overview
Exploratory Data Analysis (EDA), data quality audit, missing-value treatment, and descriptive statistical analysis of combined bicycle and scooter crossings on Seattle's Fremont Bridge for **Kovai.co Data Science Campus Drive — Task 1**.

## Task 1 Scope & Requirements
- **Analysis Period:** `2023-01-01` through `2026-11-30` (`34,320` hourly records across `1,430` calendar days).
- **Strictly Descriptive Scope:** Covers data quality verification, DST-aware missing-value treatment, feature engineering, multi-level aggregations, temporal/sidewalk analysis, anomaly inspection, STL decomposition (`period=7`), and ACF analysis. Forecasting, train/test splitting, and ML models are excluded.

## Data Source
- **Dataset:** City of Seattle Open Data — *Fremont Bridge Combined Bicycle and Scooter Counter*
- **Portal URL:** https://cos-data.seattle.gov/d/65db-xm6k
- **Local Read-Only Path (relative to `task1/`):** `../original_dataset/Fremont_Bridge_-_Combined_Bicycle_and_Scooter_Counter_20261214.csv` (`124,139` original hourly rows spanning `2012-10-02 13:00:00` to `2026-11-30 23:00:00`).

## Folder Structure
```text
task1/
├── Task_1_EDA.ipynb
├── README.md
├── requirements.txt
├── data/
│   ├── filtered_dataset.csv
│   ├── cleaned_hourly_data.csv
│   └── daily_data.csv
├── outputs/
│   ├── figures/          # 16 PNG charts (>= 200 DPI)
│   └── summaries/        # 8 summary CSVs (quality, stats, temporal, key_insights)
└── reports/
    ├── Task_1_Insights_Report.pdf
    └── Task_1_Insights_Report.docx
```

## Libraries & Installation
Tested on **Python 3.12.7** with `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`, `python-docx`, `reportlab`, `Pillow`, `nbformat`, `nbconvert`, and `ipykernel`.

```bash
cd task1
python -m venv .venv
# Activate the virtual environment, then install pinned dependencies:
pip install -r requirements.txt
```

## Reproducing the Notebook
From inside `task1/` (uses `pathlib` relative paths to `../original_dataset/`):
```bash
python -m nbconvert --to notebook --execute --inplace Task_1_EDA.ipynb
```

## Missing-Value Treatment Summary
- **Audit Results:** `0` absent hourly timestamps, `0` duplicate rows/timestamps, `0` invalid datetimes, `0` negative values, and `0` `Total != West_Sidewalk + East_Sidewalk` mismatches across all `34,305` complete records (`485` valid `0`-crossing overnight hours preserved).
- **DST Placeholders (`4` rows):** `2023-03-12`, `2024-03-10`, `2025-03-09`, and `2026-03-08` at `02:00 AM` match `America/Los_Angeles` spring-forward transitions. Flagged `DST_Placeholder=True`, set to `0` for daily summation, and excluded from hourly averages.
- **Genuine Missing (`11` rows):** Consecutive 11-hour gap on Tuesday `2023-04-18` (`00:00`–`10:00`). Imputed `West_Sidewalk` and `East_Sidewalk` separately via the median of the prior 4 weeks at the same weekday and hour (observed donors only, zero future leakage), then `Total = West_Sidewalk + East_Sidewalk`. Added `936.5` crossings (`0.02313%` of `4,049,727.5` total crossings) and left `0` unresolved missing values.

## Key Findings
1. **Multi-Year Growth (Jan–Nov Comparable):** Average daily crossings increased every year from `2,588.5` (2023) to `2,656.7` (2024, `+2.63%`), `2,938.6` (2025, `+10.61%`), and `3,541.2` (2026, `+20.51%`), totaling **`+36.80%`** cumulative growth.
2. **Monthly Seasonality (2023–2025 Complete Years):** Peaks in **Jul** (`3,768.3/day`) and troughs in **Dec** (`1,407.9/day`). Summer (Jun–Aug: `3,644.9/day`) is **`2.37x`** Winter (Dec–Feb: `1,535.5/day`, `+137.4%`).
3. **Weekly & Day-Type Contrast:** Weekdays average **`3,148.6/day`** vs. **`2,041.7/day`** on weekends (`+54.2%`). Busiest day is **Tuesday** (`3,490.9/day`) vs. **Sunday** (`1,911.1/day`, `+82.7%`).
4. **Hourly & Peak Profiles:** Weekdays are strongly bimodal (**`08:00`** at `369.1/hr`, **`17:00`** at `419.5/hr`), while weekends follow a single midday peak at **`14:00`** (`189.3/hr`). Peak 168-hour cell: **Tuesday 17:00** (`492.1/hr`).
5. **Sidewalk Usage:** `West_Sidewalk` carries **`52.9%`** (`2,143,424` crossings; `62.5/hr`) vs. `East_Sidewalk` **`47.1%`** (`1,906,304`; `55.6/hr`), though East surpassed West annually in 2025–2026.
6. **Anomalies & Time-Series Structure:** `1` upper-IQR outlier (`2026-07-06`, `6,755` crossings) represents valid summer peak demand. STL (`period=7`) attributes `63.0%` of variance to trend, `26.4%` to weekly seasonality, and `17.1%` to residuals; ACF remains strong at weekly lags (`lag 7 = 0.753`, `lag 28 = 0.683`).

## Reports
- [Task_1_Insights_Report.pdf](reports/Task_1_Insights_Report.pdf) (2-page A4 executive summary)
- [Task_1_Insights_Report.docx](reports/Task_1_Insights_Report.docx) (editable Word format)

## Limitations
- No weather, holiday, or construction records are present; seasonal and weekday interpretations do not prove causation.
- `11` imputed hours on `2023-04-18` are estimates (`0.023%` of volume); `5` consecutive `0`-crossing days (`2026-11-13` to `2026-11-17`) are retained as reported.
- Timezone-naive timestamps cannot separate repeated `01:00 AM` autumn DST fall-back hours.
