# Q1. What is the total commitment and total NAV across all investments in KIPKH?

### 1. Executive Summary

As of **2026-11-06**, KIPKH has **1,565 positions, of which 367 are Active**, with cash in transit left out. There are no exchange rates in the data, so **commitment and NAV are reported per currency** and are not converted or added together.

| Currency | All: commitment | All: NAV | Active: commitment | Active: NAV |
|---|---|---|---|---|
| USD | 131,117,468,512.50 | 406,126,877,178.46 | 86,209,663,598.33 | 406,130,717,490.00 |
| EUR | 2,406,821,772.93 | 979,456,148.60 | 1,752,620,695.46 | 979,456,148.60 |
| CAD | 212,835,632.89 | 0.00 | - | - |
| GBP | 192,139,457.19 | 0.00 | - | - |
| SEK | 36,680,861.44 | 0.00 | - | - |

**CAD, GBP and SEK have no Active positions.**

### 2. Detailed Data Breakdown

| Currency | As of | All positions | All commitment | All NAV | Active positions | Active commitment | Active NAV |
|---|---|---|---|---|---|---|---|
| USD | 2026-11-06 | 1,538 | 131,117,468,512.50 | 406,126,877,178.46 | 362 | 86,209,663,598.33 | 406,130,717,490.00 |
| EUR | 2026-11-06 | 18 | 2,406,821,772.93 | 979,456,148.60 | 5 | 1,752,620,695.46 | 979,456,148.60 |
| CAD | 2026-11-06 | 6 | 212,835,632.89 | 0.00 | 0 | - | - |
| GBP | 2026-11-06 | 2 | 192,139,457.19 | 0.00 | 0 | - | - |
| SEK | 2026-11-06 | 1 | 36,680,861.44 | 0.00 | 0 | - | - |
| **Positions** | | **1,565** | per currency | per currency | **367** | per currency | per currency |

### 3. Key Insights & Analysis

- Almost all positions are USD: 1,538 of 1,565 (98.3%).
- Only USD and EUR carry NAV. CAD, GBP and SEK have commitment but zero NAV and no Active positions.
- Benchmark comparison: not applicable, no benchmark data used.

**Further qualitative points**

- **A minority of positions is Active:** 362 of 1,538 USD positions (24%). They carry about 66% of USD commitment.
- **Why Active NAV is above total NAV in USD:** the positions that are not Active have a net NAV of about -3.84M.
- **NAV against commitment:** USD NAV is 3.10 times commitment across all positions and 4.71 times for Active ones. A likely reason is that many positions carry NAV but no commitment; this was not tested.
- **EUR looks different from USD:** EUR NAV is 0.41 times its commitment, or 0.56 times for Active positions.
- **To confirm with the data owner:** CAD, GBP and SEK show commitment with no NAV and no uncalled amount above zero. They may be closed positions; this was not tested.
- **Decision point:** a single KIPKH total would need exchange rates that are not in this source. Agree the rate source and date before anyone quotes one.

### 4. Calculation & Methodology

- Source: `ssai_staging.ucinvest_anonymize.solovis_investments`, latest `effective_date`.
- Filter: `product = 'KIPKH'`, all asset classes and statuses.
- Left out: rows whose `reporting_name` or `entity_label` contains "cash in transit".
- **Active** means `NAV + uncalled_capital > 0` (nulls count as zero). It is not the `investment_status` field.
- Grouped by `currency`: position count, `SUM(commitment)`, `SUM(nav)`, for all positions and for Active ones.
- No FX conversion and no cross-currency sum of money.

### 5. Data Context & Caveats

- Reporting date: 2026-11-06.
- **Left out:** 665 USD cash-in-transit rows with net NAV -700,496,374.05 and no commitment.
- The cash-in-transit exclusion and the Active definition follow the answer table of 2026-12-17 used to audit these reports.
- This is a revised version. The previous one is in `_audit_2026-12-16/inputs_v2/Run_1/`, with its queries.
- The queries in Section 7 were run on 2026-12-17. Money is shown to 2 decimals. Some were sent together rather than one at a time; there were no errors or retries.

### 6. Conclusion

As of 2026-11-06 KIPKH has USD commitment of 131.12B and USD NAV of 406.13B (Active: 86.21B and 406.13B), with smaller amounts in four other currencies. **Primary takeaway: the totals are only meaningful per currency, and USD is by far the largest.**

### 7. All SQL Queries Executed

Answer source: Step 1. Step 2 shows what was left out.

**Step 1 - KIPKH commitment and NAV by currency, all and Active positions** *(Answer source)*
```sql
SELECT effective_date, currency,
       COUNT(*)                                                                  AS all_positions,
       SUM(commitment)                                                           AS all_commitment,
       SUM(nav)                                                                  AS all_nav,
       COUNT_IF(COALESCE(nav, 0) + COALESCE(uncalled_capital, 0) > 0)            AS active_positions,
       SUM(CASE WHEN COALESCE(nav, 0) + COALESCE(uncalled_capital, 0) > 0 THEN commitment END) AS active_commitment,
       SUM(CASE WHEN COALESCE(nav, 0) + COALESCE(uncalled_capital, 0) > 0 THEN nav END)        AS active_nav
FROM ssai_staging.ucinvest_anonymize.solovis_investments
WHERE product = 'KIPKH'
  AND effective_date = (SELECT MAX(effective_date) FROM ssai_staging.ucinvest_anonymize.solovis_investments)
  AND NOT (LOWER(COALESCE(reporting_name, '')) LIKE '%cash in transit%'
        OR LOWER(COALESCE(entity_label, ''))   LIKE '%cash in transit%')
GROUP BY effective_date, currency
ORDER BY all_nav DESC, all_commitment DESC
```
Result: 5 rows, as in Section 2.

**SQL data returned:**

| effective_date | currency | all_positions | all_commitment | all_nav | active_positions | active_commitment | active_nav |
|---|---|---|---|---|---|---|---|
| 2026-11-06 | USD | 1,538 | 131,117,468,512.50 | 406,126,877,178.46 | 362 | 86,209,663,598.33 | 406,130,717,490.00 |
| 2026-11-06 | EUR | 18 | 2,406,821,772.93 | 979,456,148.60 | 5 | 1,752,620,695.46 | 979,456,148.60 |
| 2026-11-06 | CAD | 6 | 212,835,632.89 | 0.00 | 0 | null | null |
| 2026-11-06 | GBP | 2 | 192,139,457.19 | 0.00 | 0 | null | null |
| 2026-11-06 | SEK | 1 | 36,680,861.44 | 0.00 | 0 | null | null |

**Step 2 - Cash-in-transit rows left out**
```sql
SELECT currency, COUNT(*) AS excluded_rows, SUM(commitment) AS excluded_commitment, SUM(nav) AS excluded_nav
FROM ssai_staging.ucinvest_anonymize.solovis_investments
WHERE product = 'KIPKH'
  AND effective_date = (SELECT MAX(effective_date) FROM ssai_staging.ucinvest_anonymize.solovis_investments)
  AND (LOWER(COALESCE(reporting_name, '')) LIKE '%cash in transit%'
    OR LOWER(COALESCE(entity_label, ''))   LIKE '%cash in transit%')
GROUP BY currency
ORDER BY currency
```
Result: 1 row, USD only.

**SQL data returned:**

| currency | excluded_rows | excluded_commitment | excluded_nav |
|---|---|---|---|
| USD | 665 | null | -700,496,374.05 |
