# Data Analytics

Data analytics projects from beginner to advanced, built around the kind of requests analysts get at work.

Each project starts with a question from a colleague at Kartwheel, a **fictional** online marketplace, and ends with a recommendation. The data is public; each project links to its source. The full brief is in [index.html](index.html), which you can download and open in a browser.

## Projects

| # | Project | Level | Skills | Status |
|---|---|---|---|---|
| 1 | [The revenue nobody agrees on](01-revenue-reconciliation/) | 1. Intern | Data profiling, reconciliation, metric definitions | Not started |
| 2 | [Twenty questions by Friday](02-marketplace-sql/) | 1. Intern | Table grain, CTEs, window functions, EXPLAIN ANALYZE, Git | Not started |
| 3 | [The control tower](03-control-tower/) | 2. Analyst | Dimensional modelling, DAX, row-level security, design for decisions | Not started |
| 4 | [Who is quietly leaving?](04-customer-retention/) | 2. Analyst | Reusable Python, pandas, pytest, cohorts, RFM segments | Not started |
| 5 | [Where do shoppers give up?](05-checkout-funnel/) | 3. Product analyst | Cloud warehouse, nested event data, sessions, root-cause analysis, query cost | Not started |
| 6 | [Ship it or kill it?](06-experiment-readouts/) | 3. Product analyst | Experiment design, power, sample ratio checks, multiple comparisons | Not started |
| 7 | [Did late delivery cost us customers?](07-late-delivery-impact/) | 3. Product analyst | Causal reasoning, regression, matching, sensitivity checks | Not started |
| 8 | [The dashboard broke at 9 a.m.](08-daily-pipeline/) | 4. Analytics engineer | dbt, DuckDB, Airflow, Docker, CI, incremental models | Not started |
| 9 | [Too big for your laptop](09-clickstream-at-scale/) | 4. Analytics engineer | PySpark, Parquet, partitioning, shuffles and skew | Not started |
| 10 | [How much should we stock?](10-demand-forecast/) | 5. Senior analyst | Forecasting, backtesting, scikit-learn, LightGBM, inventory decisions | Not started |
| 11 | [Who deserves a coupon?](11-coupon-targeting/) | 5. Senior analyst | Uplift modelling, unit economics, model evaluation | Not started |
| 12 | [Ask the data anything](12-data-assistant/) | 5. Senior analyst | LLM applications, semantic layer, evaluation, guardrails | Not started |
| 13 | [Run analytics for the sale](13-big-sale/) | Final | End-to-end ownership, incident response, prioritisation, executive communication | Not started |

Status is one of: Not started, In progress, In review, Done.

## Layout

Each project folder holds its brief, write-up and code. Raw data goes in a `data/` folder inside the project, which Git ignores. Start with the [Git and GitHub guide](00-git-guide/), then read the [working rules](CONTRIBUTING.md).
