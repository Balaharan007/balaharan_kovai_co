# Fremont Bridge Daily Crossing Forecasting — Task 2

## Overview
Univariate daily time-series forecasting of combined bicycle and scooter crossings (`Total`) on Seattle's Fremont Bridge for **Kovai.co Data Science Campus Drive — Task 2**, predicting **`2026-12-01` through `2026-12-07`** and benchmarking against Seasonal Naive (`t - 7`).

## Task 2 Scope & Dependency
- **Input (Read-Only):** `../task1/data/daily_data.csv` (`1,430` daily rows, `2023-01-01` to `2026-11-30`).
- **Strict Univariate Target:** Uses `Date` and `Total` only (no East/West splits, weather, or holiday regressors, and zero December 2026 actuals).
- **Excludes:** Hourly forecasting, dashboards/APIs, deep learning, and re-doing Task 1 EDA.

## Folder Structure
```text
task2/
├── Task_2_Forecasting.ipynb
├── README.md
├── requirements.txt
├── data/
│   └── forecasting_dataset.csv
├── models/
│   └── best_model.pkl
├── outputs/
│   ├── evaluation/
│   │   ├── validation_metrics.csv
│   │   ├── test_metrics.csv
│   │   ├── model_comparison.csv
│   │   ├── backtest_predictions.csv
│   │   └── best_model_parameters.json
│   ├── figures/          # 14 executed PNG charts (>= 200 DPI; Prophet plot omitted)
│   └── forecasts/
│       ├── final_7_day_forecast.csv
│       └── seasonal_naive_forecast.csv
└── reports/
    ├── Task_2_Technical_Report.pdf
    └── Task_2_Technical_Report.docx
```

## Installation & Execution
Tested on **Python 3.12.7**:
```bash
cd task2
python -m venv .venv
# Activate venv, then install pinned dependencies:
pip install -r requirements.txt
# Run the notebook end-to-end:
python -m nbconvert --to notebook --execute --inplace Task_2_Forecasting.ipynb
```

## Validation Method & Metrics
- **Chronological Splits:** Train `2023-01-01..2026-08-31` (`1,339d`), Validation `2026-09-01..2026-10-31` (`61d`; 8 complete 7-day windows `Sep 6–Oct 31`), Independent Test `2026-11-01..2026-11-30` (`30d`; 4 complete 7-day windows `Nov 3–30`).
- **Expanding Walk-Forward:** Strict origin cutoffs with zero intra-horizon actual updates.
- **Metrics:** MAE (primary), RMSE, WAPE, MAPE (omitted on Test due to `0.0` actuals on `2026-11-13..17`), Bias, and Improvement vs. Seasonal Naive (%).

## Models, Selection & Results
| Model | Val MAE | Val RMSE | Val Imp. vs Naive | Test MAE | Test RMSE | Test Imp. vs Naive |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **SARIMA(1,1,1)(1,1,1,7) (Selected)** | **511.66** | **722.11** | **+31.13%** | **977.48** | **1,294.25** | **+22.32%** |
| Holt-Winters Add/Mul (Val only*) | 513.39 | 694.41 | +30.89% | N/A | N/A | N/A |
| Holt-Winters Add/Add | 559.46 | 727.07 | +24.69% | 1,118.87 | 1,425.83 | +11.08% |
| SARIMA(0,1,1)(0,1,1,7) | 560.82 | 724.44 | +24.51% | 1,126.72 | 1,436.46 | +10.46% |
| Holt-Winters Damped/Add | 565.71 | 727.27 | +23.85% | 1,124.67 | 1,425.84 | +10.62% |
| SARIMA(1,0,1)(1,1,1,7) | 578.65 | 741.79 | +22.11% | 1,146.44 | 1,471.41 | +8.89% |
| Seasonal Naive (`t - 7`) | 742.91 | 1,032.32 | 0.00% | 1,258.29 | 1,634.57 | 0.00% |

*\*Multiplicative Holt-Winters is invalid once Nov 13–17 zero crossings enter history. Prophet (`prophet==1.1.6`) failed in this Windows sandbox due to `cmdstanpy` `[WinError 623]` DLL relocation.*

## Final 7-Day Forecast (`2026-12-01` to `2026-12-07`)
- **Weekly Total:** **`12,228.0`** crossings (`1,746.9/day` avg) vs. Seasonal Naive `10,772.0` (`+1,456.0`).
- **Peak / Low Day:** Tuesday `2026-12-01` (`2,376`) / Sunday `2026-12-06` (`722`).

## Reports
- [Task_2_Technical_Report.pdf](reports/Task_2_Technical_Report.pdf) (2-page A4 report)
- [Task_2_Technical_Report.docx](reports/Task_2_Technical_Report.docx) (editable Word format)

## Limitations
- Univariate `Total` only (no weather, holidays, or closure logs).
- `s=7` SARIMA lacks explicit 365-day harmonics; `2026-11-13..17` zero crossings widen 95% prediction intervals.
