# 2. Twenty questions by Friday

> "I have twenty questions about sellers, repeat buyers, freight and delivery. I don't want twenty spreadsheets."
>
> Head of category

**Planned time:** 3 weeks

**Data:** [Olist marketplace data](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), about 100,000 Brazilian orders from 2016 to 2018.

**New skills:** Table grain, CTEs, window functions, EXPLAIN ANALYZE, Git

## Deliverables

- [ ] A PostgreSQL database with keys and constraints
- [ ] Twenty questions you wrote yourself, from easy to hard, each answered in SQL
- [ ] A before-and-after query plan for your two slowest queries
- [ ] A two-page findings note

**Done when:** Payment, item and order totals reconcile, or you can explain exactly why they do not.

## Getting started

Install PostgreSQL and a client such as DBeaver. Draw how the tables connect before you load anything.

**Milestones**

1. Load every table and prove nothing was lost. Show: the diagram and row counts.
2. Answer ten basic questions, then ten that need CTEs or window functions. Show: one commented file per question.
3. Speed up the two slowest queries. Show: the plans before and after, with your explanation.

**Look up:** Primary and foreign keys, table grain, join fan-out, indexes, reading a query plan

**Ask yourself:** Does the row count after each join match what you predicted?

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
