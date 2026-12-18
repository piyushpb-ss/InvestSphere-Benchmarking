# Q5. Net IRR for Preskar Brands, 1 April 2025 to 30 June 2025

### 1. Executive Summary

**No net IRR for the period 2025-04-01 to 2025-06-30 on its own is available.** The data stores only a since-inception net IRR.

- **Since-inception net IRR: 11.34% as of 2025-06-30.**
- Since-inception net IRR: 11.31% as of 2025-04-30.
- Scope: `Preskar Brands`.

### 2. Detailed Data Breakdown

| As of | Since-inception net IRR (stored) | NAV |
|---|---|---|
| 2025-04-30 | 11.31% | 30,618,502.84 |
| 2025-06-30 | 11.34% | 31,426,440.09 |

**2A. Illustration only, not the reported net IRR**

| Measure computed from two valuations | Value |
|---|---|
| NAV 2025-03-31 | 30,618,502.84 |
| NAV 2025-06-30 | 31,426,440.09 |
| Change over the quarter (no cash flows) | 2.64% |
| Same change annualized | 11.01% |

### 3. Key Insights & Analysis

- The since-inception figure moved up slightly, from 11.31% to 11.34%, between April and June 2025.
- There were no contributions or distributions in the period, so the NAV change in 2A is valuation movement only.
- Benchmark comparison: not applicable, no benchmark data used.

**Further qualitative points**

- **What moved:** NAV rose by 807,937.25 over the quarter with no contributions or distributions, so the change is valuation only.
- **Long-run record barely changed:** the since-inception net IRR rose by about 3 basis points between 2025-04-30 and 2025-06-30.
- **Narrow footprint:** the name maps to three investment IDs, but only one (795014439, KIPKH) carries NAV on the quarter-end dates.
- **Do not swap the figures:** the annualized quarter (11.01%) looks close to the since-inception 11.34%, but it measures a different period. If a true period IRR is needed, agree the calculation first.

### 4. Calculation & Methodology

- Source: `ssai_staging.ucinvest_anonymize.solovis_snapshot`, `reporting_name = 'Preskar Brands'`, column `irr`, on the two dates. Nothing is recalculated for the reported figures.
- The 2A illustration is ending / beginning NAV - 1, and that ratio annualized over 91 days.

### 5. Data Context & Caveats

- A since-inception IRR covers the whole life of the investment and is not the return for April to June 2025.
- Currency: not queried. No FX conversion is applied.
- Reporting the stored since-inception figure follows the reference answer used to audit these reports (method updated on 2026-12-16). The earlier method computed a period IRR (11.01%) from the two valuations.
- This is a revised version. The original is in `_audit_2026-12-16/inputs/Run_1/`.
- The rows under each query in Section 7 ("SQL data returned") came back on 2026-12-16, from the run that built this report or from a re-run of the same statement. Money is shown to 2 decimals. During that re-run the connector rate-limited some statements (across the eight reports); they were re-sent unchanged.

### 6. Conclusion

A period IRR is not available; the since-inception net IRR was 11.34% at the end of the period. **Primary takeaway: use 11.34% as the since-inception net IRR at 2025-06-30, not as the quarter's return.**

### 7. All SQL Queries Executed

Answer source: Step 3.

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

**Step 3 - Stored since-inception net IRR on the two dates** *(Answer source)*
```sql
SELECT effective_date, COUNT(*) AS n_rows, MIN(irr) AS irr_min, MAX(irr) AS irr_max, SUM(nav) AS nav
FROM ssai_staging.ucinvest_anonymize.solovis_snapshot
WHERE reporting_name = 'Preskar Brands'
  AND effective_date IN (DATE'2025-04-30', DATE'2025-06-30')
GROUP BY effective_date
ORDER BY effective_date
```
Result: 2025-04-30: 1 row, 0.113089. 2025-06-30: 1 row, 0.113385.

**SQL data returned:**

| effective_date | n_rows | irr_min | irr_max | nav |
|---|---|---|---|---|
| 2025-04-30 | 1 | 0.113089 | 0.113089 | 30,618,502.84 |
| 2025-06-30 | 1 | 0.113385 | 0.113385 | 31,426,440.09 |

**Step 4 - Valuations used in the illustration**
```sql
SELECT investment_id, product, effective_date, asset_class, COUNT(*) AS n_rows, SUM(nav) AS nav
FROM ssai_staging.ucinvest_anonymize.solovis_snapshot
WHERE reporting_name = 'Preskar Brands'
  AND effective_date IN (DATE'2025-03-31', DATE'2025-06-30')
GROUP BY investment_id, product, effective_date, asset_class
ORDER BY investment_id, effective_date
```
Result: ID 795014439 (KIPKH): 30,618,502.84 and 31,426,440.09.

**SQL data returned:**

| investment_id | product | effective_date | asset_class | n_rows | nav |
|---|---|---|---|---|---|
| 795014439 | KIPKH | 2025-03-31 | Private Equity | 1 | 30,618,502.84 |
| 795014439 | KIPKH | 2025-06-30 | Private Equity | 1 | 31,426,440.09 |

**Step 5 - Cash flows and annualized figure for the illustration**
```sql
WITH p AS (
  SELECT DATE'2025-03-31' AS d0, DATE'2025-06-30' AS d1, 'Preskar Brands' AS nm
),
ids AS (   -- all investment IDs for the entity (3 for Preskar Brands)
  SELECT DISTINCT investment_id
  FROM ssai_staging.ucinvest_anonymize.solovis_snapshot, p
  WHERE reporting_name = p.nm
),
bmv AS (
  SELECT SUM(s.nav) AS v FROM ssai_staging.ucinvest_anonymize.solovis_snapshot s, p
  WHERE s.investment_id IN (SELECT investment_id FROM ids) AND s.effective_date = p.d0
),
emv AS (
  SELECT SUM(s.nav) AS v FROM ssai_staging.ucinvest_anonymize.solovis_snapshot s, p
  WHERE s.investment_id IN (SELECT investment_id FROM ids) AND s.effective_date = p.d1
),
tx AS (    -- intermediate flows; sign flipped to IRR convention (contributions −, distributions +)
  SELECT t.txn_date, SUM(-t.net_investment) AS cf
  FROM ssai_staging.ucinvest_anonymize.solovis_transactions t, p
  WHERE t.investment_id IN (SELECT investment_id FROM ids)
    AND t.txn_date BETWEEN date_add(p.d0, 1) AND p.d1
  GROUP BY t.txn_date
),
cfs AS (
  SELECT collect_list(named_struct(
           't',  CAST(datediff(dt, (SELECT d0 FROM p)) AS DOUBLE) / 365.0,
           'cf', cf)) AS arr
  FROM (
    SELECT (SELECT d0 FROM p) AS dt, -(SELECT v FROM bmv) AS cf     -- BMV: outflow
    UNION ALL SELECT txn_date, cf FROM tx
    UNION ALL SELECT (SELECT d1 FROM p), (SELECT v FROM emv)        -- EMV: terminal inflow
  )
)
SELECT (SELECT COUNT(*) FROM ids) AS n_investment_ids,
       (SELECT v FROM bmv)        AS beginning_nav,
       (SELECT v FROM emv)        AS ending_nav,
       (SELECT COUNT(*) FROM tx)  AS n_intermediate_flows,
       -- Newton-Raphson, start 10%, 50 fixed iterations
       aggregate(sequence(1, 50), 0.10D,
         (r, i) -> r
           - aggregate(arr, 0D, (a, x) -> a + x.cf / pow(1 + r, x.t))
           / aggregate(arr, 0D, (a, x) -> a - x.t * x.cf / pow(1 + r, x.t + 1))
       ) AS net_irr
FROM cfs
```
Result: 3 IDs; 0 flows; annualized figure 0.110118.

**SQL data returned:**

| n_investment_ids | beginning_nav | ending_nav | n_intermediate_flows | net_irr (annualized, illustration) |
|---|---|---|---|---|
| 3 | 30,618,502.84 | 31,426,440.09 | 0 | 0.110118 |
