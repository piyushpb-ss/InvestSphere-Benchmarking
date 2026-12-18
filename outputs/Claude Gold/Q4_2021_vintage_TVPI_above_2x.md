# Q4. Solovis: 2021 vintage KIPKH PE fund holdings with TVPI greater than 2x, ranked

### 1. Executive Summary

**Two holdings qualify: Praiklamon Nairar Opportunities (3.50x) and Rohais Proplo Fund (2.21x).**

- Scope: KIPKH, Private Equity, vintage 2021, stored TVPI strictly above 2.0. As of **2026-11-06**.
- Both have zero NAV and TVPI equal to DPI, so the multiple is realized.
- **Both are recorded as co-investments, not fund commitments, and both are `Inactive`.** If "PE fund" means fund commitments and separate accounts only, no 2021 holding exceeds 2x.

### 2. Detailed Data Breakdown

| Rank | Holding | Manager | Strategy | Type / status | TVPI | DPI | Net IRR | NAV | Commitment |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Praiklamon Nairar Opportunities | Trahol Asset Management | Buyout Co-Investment | Co-investment / Inactive | 3.50x | 3.50x | 38.16% | 0.00 | 334,949,671.60 |
| 2 | Rohais Proplo Fund | Trahol Asset Management | Buyout Co-Investment | Co-investment / Inactive | 2.21x | 2.21x | 23.52% | 0.00 | 84,062,390.90 |
| **Total** | 2 holdings | | | | - | - | - | 0.00 | 419,012,062.50 |

**2A. Stored cash amounts**

| Holding | Capital called | Distributions (stored sign) |
|---|---|---|
| Praiklamon Nairar Opportunities | 306,559,759 | -876,107,172 |
| Rohais Proplo Fund | 79,859,272 | -152,193,705 |

### 3. Key Insights & Analysis

- 2 of 35 KIPKH 2021 PE holdings exceed 2x. The next highest TVPI is 1.74x.
- Praiklamon has both the higher multiple and about four times the commitment of Rohais.
- Both come from one manager, Trahol Asset Management.
- **Data point to check:** distributions divided by capital called gives about 2.86x for Praiklamon and 1.91x for Rohais, below the stored DPI of 3.50x and 2.21x. The stored values are reported as required; the difference was not investigated.
- Benchmark comparison: not applicable, no benchmark data used.

**Further qualitative points**

- **Rare outcome:** 2 of 35 holdings (about 6%) cleared 2x, so strong results in this vintage are the exception so far.
- **Locked in:** both positions have no remaining NAV, so their multiples rest on money already returned, not on valuations.
- **Question to raise:** if the reader means fund commitments only, the answer is "none". Agree the definition of "PE fund holding" before circulating this result.

### 4. Calculation & Methodology

- Source: `ssai_staging.ucinvest_anonymize.solovis_investments` (Solovis investment master).
- Filters: `product = 'KIPKH'`, `asset_class = 'Private Equity'`, `vintage = 2021`, `tvpi > 2.0` (unrounded), latest `effective_date`.
- Sorted by `tvpi` descending, one row per holding.
- TVPI, DPI, IRR, NAV and commitment are stored values; nothing is recalculated. The 2A ratios are simple division shown only as a data check.
- No filter on `pe_investment_type`, per the method.

### 5. Data Context & Caveats

- Reporting date: 2026-11-06.
- Scope: KIPKH only.
- Currency: the currency tag of these two holdings was not queried. No FX conversion is applied.
- The daily position snapshot holds only positions with non-zero exposure, so it is not used as the source for realized holdings like these.
- Execution: some statements were sent together rather than one at a time. No rate-limit errors or retries occurred when the report was first built.
- The rows under each query in Section 7 ("SQL data returned") came back on 2026-12-16, from the run that built this report or from a re-run of the same statement. Money is shown to 2 decimals. During that re-run the connector rate-limited some statements (across the eight reports); they were re-sent unchanged.

### 6. Conclusion

Two 2021-vintage KIPKH Private Equity holdings are above 2x, led by Praiklamon Nairar Opportunities. **Primary takeaway: both winners are realized buyout co-investments from one manager, not fund commitments.**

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

**Step 3 - Qualifying holdings** *(Answer source)*
```sql
SELECT effective_date, product, investment_id, reporting_name, manager_name,
       vintage, strategy, strategy_bucket, nav, commitment, irr, tvpi, dpi
FROM ssai_staging.ucinvest_anonymize.solovis_investments
WHERE product = 'KIPKH'
  AND asset_class = 'Private Equity'
  AND vintage = 2021
  AND tvpi > 2.0
  AND effective_date = (SELECT MAX(effective_date)
                        FROM ssai_staging.ucinvest_anonymize.solovis_investments
                        WHERE product = 'KIPKH')
ORDER BY tvpi DESC
```
Result: 2 rows, as in Section 2 (investment IDs 576042596 and 883140605).

**SQL data returned:**

| effective_date | product | investment_id | reporting_name | manager_name | vintage | strategy | strategy_bucket | nav | commitment | irr | tvpi | dpi |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-06 | KIPKH | 576042596 | Praiklamon Nairar Opportunities | Trahol Asset Management | 2021 | Private Equity > Buyout > Buyout Co-Investment | Buyout | 0.00 | 334,949,671.60 | 0.3816 | 3.5038 | 3.5038 |
| 2026-11-06 | KIPKH | 883140605 | Rohais Proplo Fund | Trahol Asset Management | 2021 | Private Equity > Buyout > Buyout Co-Investment | Buyout | 0.00 | 84,062,390.90 | 0.2352 | 2.2092 | 2.2092 |

**Step 4 - Cohort size, next-highest TVPI and type of the qualifying holdings**
```sql
SELECT COUNT(*) AS pe_2021_holdings,
       COUNT(tvpi) AS with_tvpi,
       SUM(CASE WHEN tvpi > 2.0 THEN 1 ELSE 0 END) AS above_2x,
       MAX(CASE WHEN tvpi <= 2.0 THEN tvpi END) AS highest_tvpi_not_qualifying,
       CONCAT_WS(', ', COLLECT_SET(CASE WHEN tvpi > 2.0 THEN CONCAT(reporting_name, ' [', COALESCE(pe_investment_type, 'no type'), '; ', COALESCE(investment_status, 'no status'), '; capital_called ', COALESCE(CAST(CAST(capital_called AS DECIMAL(20,0)) AS STRING), 'n/a'), '; distributions ', COALESCE(CAST(CAST(distributions AS DECIMAL(20,0)) AS STRING), 'n/a'), ']') END)) AS qualifying_detail
FROM ssai_staging.ucinvest_anonymize.solovis_investments
WHERE product = 'KIPKH'
  AND asset_class = 'Private Equity'
  AND vintage = 2021
  AND effective_date = (SELECT MAX(effective_date)
                        FROM ssai_staging.ucinvest_anonymize.solovis_investments
                        WHERE product = 'KIPKH')
```
Result: 35 holdings, all with TVPI; 2 above 2x; next highest 1.7435; both qualifiers `Co-investment` and `Inactive`, with the cash amounts in table 2A.

**SQL data returned:**

| pe_2021_holdings | with_tvpi | above_2x | highest_tvpi_not_qualifying |
|---|---|---|---|
| 35 | 35 | 2 | 1.7435 |

`qualifying_detail`:

- Rohais Proplo Fund [Co-investment; Inactive; capital_called 79859272; distributions -152193705]
- Praiklamon Nairar Opportunities [Co-investment; Inactive; capital_called 306559759; distributions -876107172]
