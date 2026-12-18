# Q6. Total NAV for all Private Equity investments as of the latest date

### 1. Executive Summary

As of **2026-11-06**, Private Equity NAV across all products is reported by currency, with cash in transit left out. NAV is not converted (no exchange rates), so no total across currencies is given.

- **USD: 54,164,509,177.75** over 1,440 positions (Active: 54,164,509,177.75 over 244).
- **EUR: 1,010,910,114.50** over 34 positions (Active: 1,010,910,114.50 over 3).
- GBP, SEK and HKD: zero NAV and no Active positions.

### 2. Detailed Data Breakdown

| Currency | All positions | All NAV | Active positions | Active NAV |
|---|---|---|---|---|
| USD | 1,440 | 54,164,509,177.75 | 244 | 54,164,509,177.75 |
| EUR | 34 | 1,010,910,114.50 | 3 | 1,010,910,114.50 |
| GBP | 6 | 0.00 | 0 | - |
| SEK | 3 | 0.00 | 0 | - |
| HKD | 1 | 0.00 | 0 | - |

### 3. Key Insights & Analysis

- Only USD and EUR carry NAV.
- Active positions hold all the NAV: the Active figures equal the all-positions figures in every currency.
- Benchmark comparison: not applicable, no benchmark data used.

**Further qualitative points**

- **Few positions carry the value:** 244 of 1,440 USD positions (17%) are Active and hold all USD NAV.
- **EUR is highly concentrated:** three Active positions hold all EUR Private Equity NAV, and one KIDKL position holds about 89% of it.
- **Where the money sits:** in USD, KIPKH holds 40.54B (about 75%) and KIDKL 13.63B; AIBF and EXXTX carry no PE NAV (Step 3).
- **To check with the data owner:** 8 USD positions with zero NAV carry -712.16M of uncalled capital (Step 4). Negative uncalled capital looks like a data issue (inference, not verified). It does not change NAV.

### 4. Calculation & Methodology

- Source: `ssai_staging.ucinvest_anonymize.solovis_investments`, latest `effective_date`.
- Filter: `asset_class = 'Private Equity'`, all products and PE investment types.
- Left out: rows whose `reporting_name` or `entity_label` contains "cash in transit".
- **Active** means `NAV + uncalled_capital > 0` (nulls count as zero). It is not the `investment_status` field.
- Grouped by `currency`: position count and `SUM(nav)`, for all positions and for Active ones.

### 5. Data Context & Caveats

- Reporting date: 2026-11-06.
- **Left out:** 12 USD cash-in-transit rows with NAV -2,507,395.82 and no uncalled capital; none is Active.
- Currencies are not converted and should not be added together.
- This is a broad PE scope, not comparable with the funds-only population used for Q7.
- The cash-in-transit exclusion and the Active definition follow the answer table of 2026-12-17 used to audit these reports.
- This is a revised version. The previous one is in `_audit_2026-12-16/inputs_v2/Run_1/`, with its queries.
- The queries in Section 7 were run on 2026-12-17. Money is shown to 2 decimals. Some were sent together rather than one at a time; there were no errors or retries.

### 6. Conclusion

Private Equity NAV is 54.16B in USD and 1.01B in EUR as of 2026-11-06. **Primary takeaway: PE NAV is reported per currency, with USD by far the largest, and all of it sits in Active positions.**

### 7. All SQL Queries Executed

Answer source: Step 1.

**Step 1 - PE NAV by currency, all and Active positions** *(Answer source)*
```sql
SELECT effective_date, currency,
       COUNT(*)                                                                  AS all_positions,
       SUM(nav)                                                                  AS all_nav,
       COUNT_IF(COALESCE(nav, 0) + COALESCE(uncalled_capital, 0) > 0)            AS active_positions,
       SUM(CASE WHEN COALESCE(nav, 0) + COALESCE(uncalled_capital, 0) > 0 THEN nav END) AS active_nav
FROM ssai_staging.ucinvest_anonymize.solovis_investments
WHERE asset_class = 'Private Equity'
  AND effective_date = (SELECT MAX(effective_date) FROM ssai_staging.ucinvest_anonymize.solovis_investments)
  AND NOT (LOWER(COALESCE(reporting_name, '')) LIKE '%cash in transit%'
        OR LOWER(COALESCE(entity_label, ''))   LIKE '%cash in transit%')
GROUP BY effective_date, currency
ORDER BY currency
```
Result: 5 rows, as in Section 2.

**SQL data returned:**

| effective_date | currency | all_positions | all_nav | active_positions | active_nav |
|---|---|---|---|---|---|
| 2026-11-06 | EUR | 34 | 1,010,910,114.50 | 3 | 1,010,910,114.50 |
| 2026-11-06 | GBP | 6 | 0.00 | 0 | null |
| 2026-11-06 | HKD | 1 | 0.00 | 0 | null |
| 2026-11-06 | SEK | 3 | 0.00 | 0 | null |
| 2026-11-06 | USD | 1,440 | 54,164,509,177.75 | 244 | 54,164,509,177.75 |

**Step 2 - Cash-in-transit rows left out**
```sql
SELECT currency, COUNT(*) AS excluded_rows,
       COUNT_IF(COALESCE(nav, 0) + COALESCE(uncalled_capital, 0) > 0) AS excluded_active,
       SUM(nav) AS excluded_nav, SUM(uncalled_capital) AS excluded_uncalled
FROM ssai_staging.ucinvest_anonymize.solovis_investments
WHERE asset_class = 'Private Equity'
  AND effective_date = (SELECT MAX(effective_date) FROM ssai_staging.ucinvest_anonymize.solovis_investments)
  AND (LOWER(COALESCE(reporting_name, '')) LIKE '%cash in transit%'
    OR LOWER(COALESCE(entity_label, ''))   LIKE '%cash in transit%')
GROUP BY currency
ORDER BY currency
```
Result: 1 row, USD only.

**SQL data returned:**

| currency | excluded_rows | excluded_active | excluded_nav | excluded_uncalled |
|---|---|---|---|---|
| USD | 12 | 0 | -2,507,395.82 | 0.00 |

**Step 3 - Product by currency, a check that the subtotals re-add**
```sql
SELECT currency, product,
       COUNT(*) AS all_positions, SUM(nav) AS all_nav,
       COUNT_IF(COALESCE(nav, 0) + COALESCE(uncalled_capital, 0) > 0) AS active_positions,
       SUM(CASE WHEN COALESCE(nav, 0) + COALESCE(uncalled_capital, 0) > 0 THEN nav END) AS active_nav
FROM ssai_staging.ucinvest_anonymize.solovis_investments
WHERE asset_class = 'Private Equity'
  AND effective_date = (SELECT MAX(effective_date) FROM ssai_staging.ucinvest_anonymize.solovis_investments)
  AND NOT (LOWER(COALESCE(reporting_name, '')) LIKE '%cash in transit%'
        OR LOWER(COALESCE(entity_label, ''))   LIKE '%cash in transit%')
GROUP BY currency, product
ORDER BY currency, all_nav DESC
```
Result: 15 rows; subtotals re-add to the Step 1 counts and NAV for each currency.

**SQL data returned:**

| currency | product | all_positions | all_nav | active_positions | active_nav |
|---|---|---|---|---|---|
| EUR | KIDKL | 11 | 904,385,641.26 | 1 | 904,385,641.26 |
| EUR | KIPKH | 13 | 106,524,473.24 | 2 | 106,524,473.24 |
| EUR | AIBF | 1 | 0.00 | 0 | null |
| EUR | EXXTX | 9 | 0.00 | 0 | null |
| GBP | KIPKH | 2 | 0.00 | 0 | null |
| GBP | KIDKL | 2 | 0.00 | 0 | null |
| GBP | EXXTX | 2 | 0.00 | 0 | null |
| HKD | KIDKL | 1 | 0.00 | 0 | null |
| SEK | KIPKH | 1 | 0.00 | 0 | null |
| SEK | EXXTX | 1 | 0.00 | 0 | null |
| SEK | KIDKL | 1 | 0.00 | 0 | null |
| USD | KIPKH | 579 | 40,536,838,502.68 | 204 | 40,536,838,502.68 |
| USD | KIDKL | 564 | 13,627,670,675.07 | 40 | 13,627,670,675.07 |
| USD | AIBF | 17 | 0.00 | 0 | null |
| USD | EXXTX | 280 | 0.00 | 0 | null |

**Step 4 - Positions with NAV plus uncalled capital below zero that stay in**
```sql
SELECT currency, COUNT(*) AS positions, SUM(nav) AS nav, SUM(uncalled_capital) AS uncalled
FROM ssai_staging.ucinvest_anonymize.solovis_investments
WHERE asset_class = 'Private Equity'
  AND effective_date = (SELECT MAX(effective_date) FROM ssai_staging.ucinvest_anonymize.solovis_investments)
  AND NOT (LOWER(COALESCE(reporting_name, '')) LIKE '%cash in transit%'
        OR LOWER(COALESCE(entity_label, ''))   LIKE '%cash in transit%')
  AND ROUND(COALESCE(nav, 0) + COALESCE(uncalled_capital, 0), 2) < -0.01
GROUP BY currency
ORDER BY currency
```
Result: 1 row, USD only.

**SQL data returned:**

| currency | positions | nav | uncalled |
|---|---|---|---|
| USD | 8 | 0.00 | -712,162,253.78 |
