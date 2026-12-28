# 8. The dashboard broke at 9 a.m.

> "Your dashboard depends on you running scripts. Take a holiday and the company goes blind. Fix that."
>
> Data platform lead

**Planned time:** 4 weeks

**Data:** [Olist marketplace data](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), split into daily files that arrive one at a time.

**New skills:** dbt, DuckDB, Airflow, Docker, CI, incremental models

## Deliverables

- [ ] Python ingestion that is safe to run twice
- [ ] A dbt project in layers: staging, intermediate, marts
- [ ] Tests for keys, freshness and business rules, run on each push with GitHub Actions
- [ ] A daily Airflow schedule in Docker, with alerts and backfill
- [ ] A runbook for a failed load

**Done when:** Late, duplicate and malformed files are handled without manual clean-up. Build locally on DuckDB, then run the marts on BigQuery.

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
