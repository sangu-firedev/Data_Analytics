# 9. Too big for your laptop

> "I need sessions, conversion and abandoned carts by category, across months of clicks."
>
> Search and discovery lead

**Planned time:** 2 weeks

**Data:** [multi-category store events](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store); one month alone is a multi-gigabyte file.

**New skills:** PySpark, Parquet, partitioning, shuffles and skew

## Deliverables

- [ ] A partitioned Parquet version of the raw events
- [ ] The same session model in DuckDB and in PySpark on Databricks Free Edition
- [ ] A comparison of time, cost and effort, with a recommendation

**Done when:** Both engines return the same numbers, and you can say when Spark is not worth it. Free Edition has compute quotas, so develop on one day of data first.

---

Fill in everything below. When the project is finished, move "Recommendation" to the top of this page.

## Recommendation

_The decision and your recommendation, in two sentences._

## Evidence

_One chart or table that carries the argument._

## Approach

_What one row means in each table, the rules you applied, and how you checked your totals._

## Limits

_What could change this conclusion._

## What I got wrong

_And how you caught it._

## How to run it

_Where to download the data, where to put it, and the commands to run._
