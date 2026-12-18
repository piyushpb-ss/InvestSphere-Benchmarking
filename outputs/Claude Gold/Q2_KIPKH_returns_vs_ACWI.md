# Q2. KIPKH MTD, QTD, YTD, FYTD, 1Y, 3Y, 5Y and 10Y return as of March 31, 2026 versus ACWI

### 1. Executive Summary

As of **2026-03-31**, **KIPKH beat ACWI over MTD, QTD and YTD, and trailed it over FYTD, 1Y, 3Y, 5Y and 10Y.**

- MTD: KIPKH -6.99% vs ACWI -9.45% (+2.46 pp).
- 1Y: +21.62% vs +27.50% (-5.88 pp).
- 10Y annualized: +11.84% vs +15.37% (-3.53 pp).
- ACWI is represented by the anonymized series `Benchmark 3893`.

### 2. Detailed Data Breakdown

| Period | Basis | Monthly observations | KIPKH % | ACWI (Benchmark 3893) % | Excess (pp) |
|---|---|---|---|---|---|
| MTD | Cumulative | 1 | -6.99 | -9.45 | +2.46 |
| QTD | Cumulative | 3 | -2.95 | -4.24 | +1.29 |
| YTD | Cumulative | 3 | -2.95 | -4.24 | +1.29 |
| FYTD | Cumulative (from 1 July) | 9 | +8.61 | +10.26 | -1.65 |
| 1Y | Annualized | 12 | +21.62 | +27.50 | -5.88 |
| 3Y | Annualized | 36 | +16.23 | +22.67 | -6.44 |
| 5Y | Annualized | 60 | +9.54 | +12.83 | -3.29 |
| 10Y | Annualized | 120 | +11.84 | +15.37 | -3.53 |

### 3. Key Insights & Analysis

- KIPKH fell less than ACWI in the March 2026 drawdown (MTD) and in the quarter.
- The largest shortfall is over 3 years (-6.44 pp a year), followed by 1 year (-5.88 pp).
- The smallest shortfall among the longer windows is FYTD (-1.65 pp).
- QTD and YTD are identical because the calendar quarter and year both start on 1 January.
- The data alone does not explain the gap. A total plan usually holds less equity than an all-equity index, but that was not tested.

**Further qualitative points**

- **Pattern:** KIPKH lost less when the index fell (MTD, QTD, YTD) and gained less when it rose (FYTD to 10Y).
- **Size of the gap in proportion:** KIPKH's return was about 74% of ACWI's over the March fall, and about 79% (1Y), 72% (3Y), 74% (5Y) and 77% (10Y) of ACWI's gains. These are simple ratios of the two returns, not formal capture ratios.
- **Absolute result:** despite trailing the index, KIPKH is positive over every window from FYTD to 10Y, including 11.84% a year over 10 years.
- **Trend:** the annual shortfall is wider over 1 and 3 years (-5.88 and -6.44 pp) than over 5 and 10 years (-3.29 and -3.53 pp), so relative performance has weakened recently.
- **Caution for readers:** ACWI is an all-equity index and may not be the plan's policy benchmark, so the gap is not by itself a measure of manager skill (judgement, not tested).

### 4. Calculation & Methodology

- KIPKH monthly returns: `ssai_staging.ucinvest_anonymize.solovis_asset_class_monthly_perf`, column `ptf_return`, filters `product = 'KIPKH'`, `asset_class = 'KIPKH'`, `full_path IN ('Class Scheme||KIPKH','Strategy||KIPKH')`, month-end dates.
- ACWI monthly returns: `ssai_staging.ucinvest_anonymize.time_series`, `asset = 'Benchmark 3893'`; the last level on or before each month-end, divided by the prior month-end level, minus 1.
- Cumulative return = product of (1 + r) - 1.
- Annualized return = (1 + cumulative)^(12 / months) - 1, for 1Y, 3Y, 5Y and 10Y.
- Excess = KIPKH - ACWI, in percentage points, calculated from unrounded returns.
- Windows: MTD 1, QTD 3, YTD 3, FYTD 9, 1Y 12, 3Y 36, 5Y 60, 10Y 120 months. Observation counts match for every period.
- The source table's `bench_return` column is not used.

### 5. Data Context & Caveats

- Reporting date: 2026-03-31.
- Scope: KIPKH total plan.
- Currency: not confirmed in the tables. No FX conversion is applied.
- ACWI identification rests on the methodology naming `Benchmark 3893`; the series label is anonymized.
- `Benchmark 3893` has no value on 2026-02-28, so the 2026-02-27 level is used as February month-end. In all, 35 of the 122 month-ends in the window use an earlier observation.
- Execution: the two input checks were sent together rather than one at a time. No rate-limit errors or retries occurred when the report was first built.
- The rows under each query in Section 7 ("SQL data returned") came back on 2026-12-16, from the run that built this report or from a re-run of the same statement. Money is shown to 2 decimals. During that re-run the connector rate-limited some statements (across the eight reports); they were re-sent unchanged.

### 6. Conclusion

KIPKH protected better than ACWI in the latest month and quarter but lagged over every longer window. **Primary takeaway: over 1 to 10 years KIPKH trails ACWI by about 3.3 to 6.4 percentage points a year.**

### 7. All SQL Queries Executed

Answer source: Step 5.

**Step 1 - Check catalogue access on the first Databricks connector** (failed: catalogue not available on that connector)
```sql
SHOW TABLES IN ssai_staging.ucinvest_anonymize
```
Result: `[NO_SUCH_CATALOG_EXCEPTION] Catalog 'ssai_staging' was not found.`

**Step 2 - Same check on the second connector** (all later steps use this one)
```sql
SHOW TABLES IN ssai_staging.ucinvest_anonymize
```
Result: 16 tables.

**SQL data returned:**

`barra_risk_snapshot`, `burgiss_entity_characteristics`, `burgiss_holdings`, `burgiss_investment_attributes`, `port_group_risk_contribution`, `product_country_active_exposure`, `risk_contribution`, `sec_lending_fund_data`, `sec_lending_investment_data`, `solovis_asset_class_monthly_perf`, `solovis_benchmark_weights`, `solovis_investment_monthly_perf`, `solovis_investments`, `solovis_snapshot`, `solovis_transactions`, `time_series`

**Step 3 - KIPKH monthly return coverage**
```sql
WITH params AS (
  SELECT DATE'2026-03-31' AS asof
)
SELECT COUNT(*) AS n_months, MIN(end_date) AS first_month, MAX(end_date) AS last_month, COUNT(DISTINCT end_date) AS n_distinct_months
FROM ssai_staging.ucinvest_anonymize.solovis_asset_class_monthly_perf, params
WHERE product = 'KIPKH'
  AND asset_class = 'KIPKH'
  AND full_path IN ('Class Scheme||KIPKH', 'Strategy||KIPKH')
  AND end_date BETWEEN add_months(asof, -120) AND asof
  AND end_date = last_day(end_date)
```
Result: 121 months, 2016-03-31 to 2026-03-31, no duplicates.

**SQL data returned:**

| n_months | first_month | last_month | n_distinct_months |
|---|---|---|---|
| 121 | 2016-03-31 | 2026-03-31 | 121 |

**Step 4 - ACWI month-end coverage**
```sql
WITH params AS (
  SELECT DATE'2026-03-31' AS asof, 'Benchmark 3893' AS acwi_asset
),
lvl AS (
  SELECT m, obs_date, value FROM (
    SELECT last_day(t.date) AS m, t.date AS obs_date, t.value,
           ROW_NUMBER() OVER (PARTITION BY last_day(t.date) ORDER BY t.date DESC) AS rn
    FROM ssai_staging.ucinvest_anonymize.time_series t, params p
    WHERE t.asset = p.acwi_asset
      AND t.date BETWEEN add_months(p.asof, -121) AND p.asof
  ) WHERE rn = 1
)
SELECT COUNT(*) AS n_month_ends, MIN(m) AS first_month, MAX(m) AS last_month,
       MAX_BY(obs_date, m) AS last_obs_date,
       SUM(CASE WHEN obs_date <> m THEN 1 ELSE 0 END) AS months_using_earlier_obs,
       MAX(CASE WHEN m = DATE'2026-02-28' THEN obs_date END) AS feb_2026_obs_date
FROM lvl
```
Result: 122 month-ends, 2016-02-29 to 2026-03-31; 35 use an earlier observation; February 2026 uses 2026-02-27.

**SQL data returned:**

| n_month_ends | first_month | last_month | last_obs_date | months_using_earlier_obs | feb_2026_obs_date |
|---|---|---|---|---|---|
| 122 | 2016-02-29 | 2026-03-31 | 2026-03-31 | 35 | 2026-02-27 |

**Step 5 - Period returns, KIPKH vs ACWI** *(Answer source)*
```sql
WITH params AS (
  SELECT DATE'2026-03-31' AS asof, 'Benchmark 3893' AS acwi_asset
),
ptf AS (  -- monthly total-plan returns
  SELECT end_date AS m, ptf_return AS r
  FROM ssai_staging.ucinvest_anonymize.solovis_asset_class_monthly_perf, params
  WHERE product = 'KIPKH'
    AND asset_class = 'KIPKH'
    AND full_path IN ('Class Scheme||KIPKH', 'Strategy||KIPKH')
    AND end_date BETWEEN add_months(asof, -120) AND asof
    AND end_date = last_day(end_date)
),
lvl AS (  -- last observation on/before each month-end
  SELECT m, value FROM (
    SELECT last_day(t.date) AS m, t.value,
           ROW_NUMBER() OVER (PARTITION BY last_day(t.date) ORDER BY t.date DESC) AS rn
    FROM ssai_staging.ucinvest_anonymize.time_series t, params p
    WHERE t.asset = p.acwi_asset
      AND t.date BETWEEN add_months(p.asof, -121) AND p.asof
  ) WHERE rn = 1
),
bm AS (
  SELECT m, try_divide(value, LAG(value) OVER (ORDER BY m)) - 1 AS r FROM lvl
),
j AS (
  SELECT p.m, p.r AS ptf_r, b.r AS bm_r FROM ptf p JOIN bm b USING (m)
),
periods AS (
  SELECT * FROM VALUES
    ('MTD', 1, false), ('QTD', 3, false), ('YTD', 3, false), ('FYTD', 9, false),
    ('1Y', 12, true), ('3Y', 36, true), ('5Y', 60, true), ('10Y', 120, true)
    AS t(period, months, annualize)
),
agg AS (
  SELECT pd.period, pd.months, pd.annualize, COUNT(*) AS n_obs,
         EXP(SUM(LN(1 + ptf_r))) AS ptf_cum,
         EXP(SUM(LN(1 + bm_r)))  AS bm_cum
  FROM periods pd
  JOIN j ON j.m > add_months((SELECT asof FROM params), -pd.months)
  GROUP BY pd.period, pd.months, pd.annualize
)
SELECT period,
       n_obs,
       ROUND(100 * (CASE WHEN annualize THEN pow(ptf_cum, 12.0 / months) ELSE ptf_cum END - 1), 2) AS kipkh_return_pct,
       ROUND(100 * (CASE WHEN annualize THEN pow(bm_cum,  12.0 / months) ELSE bm_cum  END - 1), 2) AS acwi_return_pct,
       ROUND(100 * ((CASE WHEN annualize THEN pow(ptf_cum, 12.0 / months) ELSE ptf_cum END)
                  - (CASE WHEN annualize THEN pow(bm_cum,  12.0 / months) ELSE bm_cum  END)), 2) AS excess_pct
FROM agg
ORDER BY months, period
```
Result: 8 rows, as in Section 2.

**SQL data returned:**

| period | n_obs | kipkh_return_pct | acwi_return_pct | excess_pct |
|---|---|---|---|---|
| MTD | 1 | -6.99 | -9.45 | 2.46 |
| QTD | 3 | -2.95 | -4.24 | 1.29 |
| YTD | 3 | -2.95 | -4.24 | 1.29 |
| FYTD | 9 | 8.61 | 10.26 | -1.65 |
| 1Y | 12 | 21.62 | 27.50 | -5.88 |
| 3Y | 36 | 16.23 | 22.67 | -6.44 |
| 5Y | 60 | 9.54 | 12.83 | -3.29 |
| 10Y | 120 | 11.84 | 15.37 | -3.53 |
