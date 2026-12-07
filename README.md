# intro-to-analytics-jw

Coursework for **Network and Business Analytics** at Kozminski University (autumn 2026).
**Author:** Jakub Wojciechowski

The repository contains class exercises, homework and two projects. The main piece of work is the **Full Project**, which continues the **Mini Project**.

---

## Full Project – How should a small Polish firm keep its cash reserve?

**Question:** should a small firm keep its cash reserve in PLN, in foreign currencies (EUR, USD, CHF, GBP) or in gold, to protect it against inflation (2013–2026)?

**Data (collected with Python via APIs):**

| Source | Variable | Frequency | Period |
|---|---|---|---|
| NBP API | Gold price (PLN per gram) | Daily | Jan 2013 – Nov 2026 |
| NBP API, table A | EUR, USD, CHF, GBP exchange rates | Daily | Jan 2013 – Nov 2026 |
| Eurostat | HICP price index for Poland | Monthly | Jan 2013 – Oct 2026 |

Data quality was checked (missing values, duplicates, date gaps, outliers) before the analysis.

**Methods – four levels of business analytics:**

- **Descriptive:** log returns, yearly volatility, correlation, real value of 100 PLN, KPI table
- **Diagnostic:** decomposition of the gold price, OLS regression with diagnostics, correlation and cross-correlation, ADF and Granger causality tests, ANOVA, behaviour in crises
- **Predictive:** Mann-Kendall trend test, ARIMA (tested on the last 12 months against a naive forecast), GARCH(1,1) with Student-t for risk
- **Prescriptive:** simulation of gold/EUR mixes on all 12-, 36- and 60-month periods since 2013, decision rules, scenarios for a reserve of 100,000 PLN

**Key results:**

- Cash in PLN lost 37.5% of its real value since 2013; all four currencies also lost real value.
- Gold gained 4.9% a year above inflation, but with 17.4% yearly volatility and a real drawdown of up to 28.5%.
- 80% of the growth of gold in PLN came from the world gold price, only 20% from a weaker złoty.
- Recommendation: split the reserve into an operating part (50% gold / 50% EUR, or PLN on a deposit if the firm cannot accept a loss) and a long-term part (60–80% gold, the rest in EUR).

**Limitations:** no bank interest, transaction costs or taxes; the results are based on 2013–2026.

**Files:** report (PDF/DOCX), Jupyter notebook, CSV data files and figures in `Full Project/`.

## Mini Project – Gold or foreign currency?

Data collection (theory-first approach) and exploratory data analysis: gold prices and exchange rates from the NBP API and HICP inflation from Eurostat (2013–2026). The Full Project builds on this data. Files in `Mini Project/`.

## Homework (`Zadania domowe/`)

| Topic | Files |
|---|---|
| Python basics | `..._homework_1_3.ipynb` |
| Eurostat data on AI use in enterprises | `..._homework_2_1_data.ipynb` + slides |
| Data collection with an API (Yahoo Finance) | `api.ipynb` |
| Web scraping (Y Combinator blog, quotes) | `..._homework_3_1_y_combinator.ipynb`, `webscrapping practicses.ipynb` |
| Survey data | `Survey/..._homework_3_2_survey.ipynb` |
| Descriptive and diagnostic analytics (sales records) | `..._homework_4_1_descriptive and Diagnostics.ipynb` + slides |
| Regression model | `..._homework_4_2_regression.ipynb` + slides |
| Time series: ARIMA / GARCH on Apple (AAPL) | `..._homework_5_1_ARIMA_2026.ipynb` |
| Time series: ML forecast on Apple (AAPL) | `..._homework_5_2_time_series_2026.ipynb` |

## Class exercises (root folder)

Notebooks and scripts from classes (`Class_4*.ipynb`, `Class_5.ipynb`, `data_coll.ipynb`, `web_scrapping.ipynb`, `intro.py`, `hello.py`) with their data files.

## Technologies

Python, Jupyter Notebook, requests, eurostat, pandas, numpy, statsmodels, pmdarima, pymannkendall, arch, scipy, scikit-learn, matplotlib, seaborn

## Repository structure

```
intro-to-analytics-jw/
├── Full Project/      # final project: report, notebook, data, figures
├── Mini Project/      # data collection and EDA: report, notebook, data
├── Zadania domowe/    # homework (notebooks, slides, data)
├── Class_*.ipynb      # class exercises
└── ...                # other class files and data
```

## Data sources and licence

Data: National Bank of Poland (api.nbp.pl), Eurostat. Code: MIT License (see `LICENSE`).
