# Germany Leading Indicators: GDP Forecasting

This project screens candidate leading indicators and evaluates whether two of them can help forecast Germany's real GDP growth. It combines an Excel-based indicator screen with historical back-testing and OLS forecasting in Jupyter. The economic outlook provides context for an investment assessment; it is not a forecast of investment returns.

## Scope and data

- **Information cutoff:** 22 November 2026. Results are a historical exercise, not a current forecast.
- **Outcome:** Germany's seasonally and calendar-adjusted, price-adjusted real GDP chain index (2020 = 100).
- **Selected predictors:** year-over-year changes in quarterly authorized new buildings and the quarterly average foreign manufacturing orders volume index.
- **Forecast targets:** cumulative GDP-index growth from 2026 Q2 to 2027 Q4 (six quarters) and to 2028 Q2 (eight quarters). Q3 indicator values are excluded from the final forecasts.

The Excel input includes the prepared quarterly data. The exploratory regressions and turning-point screening were conducted in the input screening workbook, `../data/indicator_screening_2026-11-22.xlsx`; they are summarized below but are not reproduced by the Jupyter notebook, `../src/leading_indicators_backtest.ipynb` alone.

## Methods

1. **Exploratory screening:** individual regressions examined candidate indicators and lead times. Statistical significance was treated as preliminary evidence.
2. **Turning points and signals:** a Bry–Boschan-inspired approach identified local peaks and troughs. GDP-led and signal-led matching assessed matches, unmatched events, false signals and lead times within specified windows.
3. **Forecast back-testing:** direct six- and eight-quarter OLS models were evaluated at rolling historical forecast origins using expanding training windows. Only outcomes assumed available at each forecast date entered training. Models shared eligible observations and were compared with historical-mean and GDP-momentum benchmarks using MAE, RMSE and bias.
4. **Selection and sensitivity:** eight-quarter development RMSE selected permits and foreign orders; the fixed pair was evaluated on later origins and with indicators delayed by one quarter. Coefficients were re-estimated at each origin.
5. **Final fit:** separate two-predictor OLS regressions were fitted for six and eight quarters using outcomes assumed available by the cutoff.

Development origins span 2015 Q1–2018 Q3, with outcomes required to be available by 31 December 2020. Later evaluation starts in 2021 Q1 and includes 16 six-quarter and 14 eight-quarter forecasts. Historical forecast dates are assumed to occur 65 calendar days after the reference quarter ends; GDP outcomes are assumed available 55 days after their ending quarter.

## Findings

Permits plus foreign orders ranked first among pairs in the eight-quarter development screen. In the later evaluation, the pair beat both benchmarks but did not improve on permits alone:

| Later evaluation RMSE (percentage points) | Six quarters | Eight quarters |
|---|---:|---:|
| Permits alone | 1.118 | 1.775 |
| Permits + foreign orders | 1.193 | 1.974 |
| Historical mean | 1.821 | 2.172 |
| GDP momentum | 2.058 | 2.684 |

The pair's performance weakened when indicator inputs were delayed by one quarter. This supports a cautious selection and does not establish that the second indicator improves forecasting on its own.

| Forecast endpoint | Cumulative growth from 2026 Q2 | Implied GDP index |
|---|---:|---:|
| 2027 Q4 | 2.44% | 108.85 |
| 2028 Q2 | 3.33% | 109.80 |

The anchor index is 106.26. These are separate endpoint forecasts, not annual growth rates or a model-generated quarterly path.

## Repository contents

```text
data/
  indicator_screening_2026-11-22.xlsx  # Prepared quarterly input
src/
  leading_indicators_backtest.ipynb    # Back-tests, sensitivity and final fit
backtest_first_run_results/            # Forecast details, summaries and chart CSVs
```

Key outputs include `later_evaluation_summary.csv`, `timing_sensitivity_summary.csv`, `final_november_forecasts.csv` and `excel_chart_history.csv`. CSVs are snapshots of a notebook run, not live Excel formulas.

## Reproducing the analysis

Install Python, Jupyter, NumPy, pandas and openpyxl. Start Jupyter with the working directory set to the project's `src` folder, open `leading_indicators_backtest.ipynb`, and run all cells in order. The notebook expects the workbook under `../data` and writes CSVs under `../backtest_first_run_results`; rerunning export cells overwrites files with the same names. Review the notebook's date and selection settings before changing them.

## Limitations

This is an approximate pseudo-real-time exercise: it uses revised historical values and assumed release delays, not a complete historical archive of data vintages and publication dates. Forecast errors overlap across adjacent origins and evaluation samples are small. The later period was also exposed to earlier project analysis, so it is not a pristine holdout. The indicators and forecasts are associations and point estimates, not causal effects or guarantees. GDP growth alone does not determine whether an asset or country is a good investment.
