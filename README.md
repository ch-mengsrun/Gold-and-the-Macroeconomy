# Gold and the Macroeconomy

What moves the price of gold from month to month? We merge 20 years of gold prices with inflation, interest rates, the U.S. dollar, oil and silver to find out which of them move with gold, whether they help forecast next month's return, and whether those relationships changed after 2022, when gold kept rising even as interest rates climbed.

**INS-605 Data Analysis II, Final Project** · Lecturer: Sothea HAS, PhD
Mengsrun CHENG · Cheatseylakhemro KONG

> This is a historical, non-causal analysis. Nothing here is investment advice.

---

## Running it

You need Python 3.12.

```bash
pip install -r requirements.txt
jupyter notebook notebooks/gold_macro_analysis.ipynb
```

Then **Run All**. The notebook takes about 50 seconds and writes every figure to `figures/` and every table to `results/`.

The raw data files are already in `data/raw/`, so no download or API key is needed. In VS Code, select the Python environment that has the packages installed as the notebook kernel.

### Building the report

The report is written in Quarto and rendered to PDF (Quarto installs TinyTeX for the PDF step):

```bash
quarto install tinytex        # once
quarto render report/report.qmd --to pdf
```

The report reads the charts straight from `figures/`, so re-run the notebook first if you change the analysis.

---

## What it does

**Data and wrangling (Sections 1–4 of the notebook)**
- **Two sources, one table**: parses the World Bank Pink Sheet (Excel with multi-row headers and `2006M01`-style dates) and six FRED series, then aligns everything to calendar months: 250 months, January 2006 to October 2026.
- **Daily → monthly**: daily FRED series are averaged to months (a month needs at least 8 valid trading days), matching the Pink Sheet's monthly-average prices.
- **Data checks**: dates in order, no duplicates, positive prices, with a data-quality table and a missing-value plot.
- **Real data problems, handled in code**:
  - CPI for October 2025 was never published (U.S. government shutdown). It stays missing instead of being filled in.
  - FRED's oil series has gaps in 2011 and January 2015. These months were cross-checked against the World Bank's own oil prices (max difference 1.3%).
  - Oil traded at −$36.98 on 20 April 2020. Returns are computed from monthly averages, which stay positive.
- **Outliers and stationarity**: robust z-scores flag extreme months (kept, with a sensitivity check); ADF and KPSS tests confirm the returns are stationary.

**Analysis (Sections 5–10)**
- **EDA**: price trends, return distribution, ACF/PACF, rolling correlations, scatterplots, correlation heatmaps and VIF.
- **Association model**: a Gaussian GLM (identity link) with HAC (Newey–West) standard errors and a moving-block bootstrap, with and without silver.
- **Forecasting**: ARIMAX against zero, historical-mean and AR(1) baselines, using an expanding window (130 monthly forecasts from 2016) and the Diebold–Mariano test.
- **Classification**: will next month be up or down? Logistic regression, logistic on PCA, and a decision tree against a majority-class baseline.
- **PCA**: what the predictors share, with a scree plot and biplot.
- **Regime check**: a pre-specified test of whether the relationships changed after January 2022.

Every forecasting feature is lagged to when it was actually published (CPI by two months), and the models are always refitted on past data only, so nothing from the future leaks in.

---

## Key results

| Question | Answer |
|---|---|
| What moves with gold in the same month? | **Real interest rates and the dollar**, both negatively. A 1-pp rise in the real yield goes with a 7.1-pp lower gold return. Macro indicators explain about 30% of monthly returns, or 67% with silver added. |
| Do lagged indicators improve forecasts? | **No.** ARIMAX does not beat the historical average (Diebold–Mariano p = 0.58). |
| Can we predict up vs. down months? | **A little.** Logistic regression reaches ROC-AUC 0.63 (95% CI 0.52–0.71). |
| Did things change after 2022? | **Yes** (Wald p = 0.006). Gold's sensitivity to real yields fell by about three-quarters. |

---

## How it fits together

```
Sources                         notebooks/gold_macro_analysis.ipynb             Outputs
───────                         ───────────────────────────────────             ───────
World Bank Pink Sheet (Excel) ─┐
                               ├─▶ parse, validate ─▶ monthly table ─┬─▶ EDA ──────────────▶ figures/*.png
FRED: CPI, Fed funds,          │                    (data/processed) ├─▶ GLM + bootstrap ──▶ results/*.csv
real yield, breakeven, ────────┘                                     ├─▶ ARIMAX forecasts
dollar index, oil (CSV)                                              ├─▶ classification          │
                                                                     ├─▶ PCA                     ▼
                                                                     └─▶ regime check   report/report.qmd
                                                                                          → report.pdf
```

### Data sources

| Variable | Source | Series | Frequency |
|---|---|---|---|
| Gold, silver price | [World Bank Pink Sheet](https://www.worldbank.org/en/research/commodity-markets) | Monthly prices | Monthly average |
| CPI (inflation) | [FRED](https://fred.stlouisfed.org/) / BLS | `CPIAUCSL` | Monthly |
| Fed funds rate | FRED / Federal Reserve | `FEDFUNDS` | Monthly |
| 10-year real yield | FRED / Federal Reserve | `DFII10` | Daily |
| 10-year breakeven inflation | FRED | `T10YIE` | Daily |
| Broad U.S. dollar index | FRED / Federal Reserve | `DTWEXBGS` | Daily |
| WTI crude oil | FRED / EIA | `DCOILWTICO` | Daily |

All data were retrieved on 28 November 2026. The Pink Sheet file is the version updated on 3 November 2026.

---

## Files

```
Final Project/
├── data/
│   ├── raw/                 original downloads, never edited (1 Excel + 6 CSV)
│   └── processed/           gold_macro_monthly.csv: the clean, merged monthly table
├── notebooks/
│   └── gold_macro_analysis.ipynb   the full analysis, in the course lab format
├── figures/                 the 14 charts (used by the notebook and the report)
├── results/                 every table behind the report: coefficients, forecast
│                            metrics, classification scores, PCA loadings, checks
├── report/
│   ├── report.qmd           the report source (Quarto)
│   └── report.pdf           the submitted report
└── requirements.txt         Python packages
```

---

## Methods we used

- **Wrangling:** parsing a multi-header Excel file, date parsing, resampling daily → monthly, joins across sources, missing-value policy, robust z-score outliers, winsorizing, cross-source validation.
- **Statistics:** ADF and KPSS stationarity tests, Jarque–Bera, Ljung–Box, Breusch–Pagan, VIF, HAC (Newey–West) standard errors, Wald tests.
- **Models:** Gaussian GLM (= OLS), logistic GLM, ARIMA/ARIMAX (`SARIMAX`), decision tree, PCA.
- **Resampling and validation:** moving-block bootstrap (keeps the time order), expanding-window evaluation, Diebold–Mariano test, majority-class and naive baselines.
- **Libraries:** pandas, NumPy, Matplotlib, seaborn, SciPy, statsmodels, scikit-learn, openpyxl; Quarto for the report.

---

## Who did what

| Member | Part |
|---|---|
| **Cheatseylakhemro KONG** | Data sourcing and wrangling (parsing, monthly alignment, data-quality checks), association GLM, block bootstrap, PCA |
| **Mengsrun CHENG** | Exploratory data analysis and visualisation, ARIMAX forecasting and Diebold–Mariano evaluation, classification models, regime check |
| **Both** | Research design, interpretation of results, ethics, conclusion and presentation |

---

## Data credits

- **World Bank** Commodity Price Data (The Pink Sheet), published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **FRED**, Federal Reserve Bank of St. Louis, used under [FRED's terms of use](https://fred.stlouisfed.org/legal/), with data from the U.S. Bureau of Labor Statistics, the Federal Reserve Board and the U.S. Energy Information Administration.

The raw files are included only so this class project can be re-run. Full APA references are in the report.

---

## AI assistance

We're open about where AI was used. The research question, project plan and choice of data were our own. We used Claude (Anthropic) as a coding assistant to:

- review our plan against the course criteria
- write some technical parts of the code
- help identify data-quality issues
- draft the report, which we checked and edited to match the notebook outputs

We reviewed all code and text, ran the notebook, checked the reported numbers against its outputs, and each of us can explain the analysis in our own part.
