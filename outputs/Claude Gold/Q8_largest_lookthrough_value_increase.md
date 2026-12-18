# Q8. Highest increase in value across the KIPKH portfolio, look-through, 2024-12-31 to 2025-12-31

### 1. Executive Summary

**Tuno Logistics had the largest increase: +1.53B (2.39B to 3.92B, +63.83%).**

- It is held through one fund, Grapla Neska Partners/KIPKH.
- Shethen Davoth Opportunities is a close second at +1.45B, 78.4M behind, held through six funds (by fund name; 7 Burgiss fund IDs on 2025-12-31).
- Scope: KIPKH underlying companies and assets reported in Burgiss, comparing **2024-12-31** and **2025-12-31**. 12,919 were ranked. Reporting currency USD.
- This is a change in value, not an investment return.
- "Look-through" here covers only Burgiss holdings (about 80B), not the whole KIPKH NAV.

### 2. Detailed Data Breakdown

**2A. Top 10 increases**

"Fund IDs" counts distinct Burgiss fund identifiers, which can exceed the number of distinct fund names (Shethen Davoth Opportunities: 7 IDs, 6 names).

| Rank | Company / asset | Fund IDs holding it | 2024-12-31 | 2025-12-31 | Change | % change |
|---|---|---|---|---|---|---|
| 1 | Tuno Logistics | 1 | 2.39B | 3.92B | +1.53B | +63.83% |
| 2 | Shethen Davoth Opportunities | 7 | 2.01B | 3.46B | +1.45B | +72.20% |
| 3 | Gohio Skuzol Fund | 1 | 0 | 590.6M | +590.6M | n/m |
| 4 | Dratro Ciobre Partners | 5 | 0 | 574.7M | +574.7M | n/m |
| 5 | Peplepre Tejaim Growth Partners | 1 | 0 | 486.7M | +486.7M | n/m |
| 6 | Drioskazior Cotror Fund | 5 | 302.5M | 682.2M | +379.8M | +125.56% |
| 7 | Plenai Brands | 1 | 637.7M | 953.6M | +315.8M | +49.53% |
| 8 | Sasoste Logistics | 2 | 26.6M | 285.1M | +258.5M | +970.21% |
| 9 | Plochas Kliotun Holdings | 3 | 673.7M | 918.8M | +245.1M | +36.39% |
| 10 | Mebre Logistics | 1 | 656.0M | 890.2M | +234.1M | +35.69% |

**2B. Top 10 decreases**

| Rank | Company / asset | Fund IDs holding it | 2024-12-31 | 2025-12-31 | Change | % change |
|---|---|---|---|---|---|---|
| 1 | Flechachal Logistics | 249 | 2.13B | 798.9M | -1.33B | -62.54% |
| 2 | Gicox Labs | 261 | -6.60B | -7.67B | -1.08B | n/m |
| 3 | Prukon Brands | 8 | 601.0M | 0 | -601.0M | -100.00% |
| 4 | Thebraifior Health | 1 | 580.4M | 0 | -580.4M | -100.00% |
| 5 | Pliolor Media | 1 | 537.1M | 0 | -537.1M | -100.00% |
| 6 | Drepi Media | 1 | 429.1M | 0 | -429.1M | -100.00% |
| 7 | Neflain Industries | 3 | 357.5M | 0.4M | -357.1M | -99.89% |
| 8 | Lododor Drajur Opportunities | 2 | 323.1M | 0.3M | -322.8M | -99.91% |
| 9 | Saweki Health | 2 | 737.6M | 480.5M | -257.2M | -34.87% |
| 10 | Fiotel Technologies | 1 | 208.5M | 0 | -208.5M | -100.00% |

**2C. Portfolio-level look-through totals**

| Measure | Value |
|---|---|
| Total 2024-12-31 | 80.21B |
| Total 2025-12-31 | 81.64B |
| Net change | +1.44B |
| Companies ranked | 12,919 |
| Up / down | 3,783 / 4,936 |
| New / exited | 1,120 / 1,099 |

### 3. Key Insights & Analysis

- Tuno Logistics' increase (+1.53B) is larger than the net change of the whole look-through book (+1.44B).
- Ranks 3 to 5 are new positions, so their increase reflects entry into the holdings rather than appreciation.
- Sasoste Logistics has the largest percentage gain in the top 10 (+970.21%) from a small base.
- Flechachal Logistics is the largest decline (-1.33B).
- Gicox Labs has a large negative value on both dates and appears under 261 fund IDs. This does not look like an ordinary company holding and is worth checking with the data owner (inference, not verified).
- Name check: the top 10 grouped by name is identical to the top 10 grouped by entity ID.
- Benchmark comparison: not applicable, no benchmark data used.

**Further qualitative points**

- **More fell than rose:** 4,936 companies lost value and 3,783 gained, yet the look-through total still grew by 1.44B.
- **Movement is far larger than the net:** the ten biggest increases add 6.06B and the ten biggest decreases remove 5.70B, against a net change of 1.44B.
- **Exits explain many declines:** five of the ten largest decreases went to zero and two more to under 0.5M, which likely reflects exits or write-offs rather than price falls (not verified).
- **Different concentration at the top:** Tuno Logistics sits in one fund, while Shethen Davoth Opportunities is spread over seven fund IDs (six fund names), so the first is more dependent on a single manager.

### 4. Calculation & Methodology

- Source: `ssai_staging.ucinvest_anonymize.burgiss_holdings`, `product = 'KIPKH'`, both dates.
- One row per fund holding per date (latest `create_time`).
- Value = `prorata_valuation_base` (KIPKH's pro-rata share).
- Summed per `entity_guid` across all funds.
- Change = value on 2025-12-31 minus value on 2024-12-31; a company missing on a date counts as 0 on that date.
- Ranked by dollar change. % change = change / start value, shown as n/m where the start is zero or negative.

### 5. Data Context & Caveats

- Dates: 2024-12-31 and 2025-12-31. Currency: USD for every company (no holding in more than one currency).
- **Coverage:** only holdings Burgiss reports. The Solovis KIPKH total is 330.49B on 2024-12-31 and 382.72B on 2025-12-31, against look-through totals of 80.21B and 81.64B. Public equity, most fixed income and cash are not in the ranking. Burgiss values can differ from Solovis values for the same fund.
- The change includes new money, follow-on investments and partial sales, so it is not a performance figure.
- New positions and full exits are included.
- 117 companies have a negative value on at least one date; they are kept.
- "Investment" is read as an underlying company, per the look-through method, not as a fund.
- De-duplication removed no rows in this load.
- Execution: some statements were sent together rather than one at a time. No rate-limit errors or retries occurred when the report was first built.
- The rows under each query in Section 7 ("SQL data returned") came back on 2026-12-16, from the run that built this report or from a re-run of the same statement. Money is shown to 2 decimals. During that re-run the connector rate-limited some statements (across the eight reports); they were re-sent unchanged.

### 6. Conclusion

Tuno Logistics added the most value on a look-through basis in 2025, narrowly ahead of Shethen Davoth Opportunities. **Primary takeaway: Tuno Logistics, +1.53B (+63.83%), is the largest look-through value increase.**

### 7. All SQL Queries Executed

Answer source: Step 4.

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

**Step 3 - Both dates exist; raw totals**
```sql
SELECT effective_date,
       COUNT(*)                                                                  AS n_rows,
       COUNT(DISTINCT CONCAT(UPPER(burgiss_investment_guid), '|', holding_guid)) AS n_fund_holdings,
       COUNT(DISTINCT entity_guid)                                               AS n_entities,
       SUM(CASE WHEN entity_guid IS NULL THEN 1 ELSE 0 END)                      AS rows_without_entity_guid,
       SUM(prorata_valuation_base)                                               AS total_prorata
FROM ssai_staging.ucinvest_anonymize.burgiss_holdings
WHERE product = 'KIPKH' AND effective_date IN (DATE'2024-12-31', DATE'2025-12-31')
GROUP BY effective_date
ORDER BY effective_date
```
Result: 2024-12-31: 14,031 rows, 80.21B. 2025-12-31: 15,192 rows, 81.64B. No missing entity IDs.

**SQL data returned:**

| effective_date | n_rows | n_fund_holdings | n_entities | rows_without_entity_guid | total_prorata |
|---|---|---|---|---|---|
| 2024-12-31 | 14,031 | 14,031 | 11,686 | 0 | 80,206,509,186.87 |
| 2025-12-31 | 15,192 | 15,192 | 12,633 | 0 | 81,644,468,275.24 |

**Step 4 - Top 10 increases and decreases** *(Answer source)*
```sql
WITH params AS (
  SELECT 'KIPKH' AS product, DATE'2024-12-31' AS d0, DATE'2025-12-31' AS d1
),
hold AS (   -- steps 1-2: KIPKH holdings on the two dates; latest row (create_time) per fund holding per date
  SELECT effective_date,
         UPPER(burgiss_investment_guid)                           AS fund_guid,
         investment_name,
         holding_guid,
         COALESCE(entity_guid, CONCAT('holding:', holding_guid))  AS item_key,
         entity_name,
         prorata_valuation_base                                   AS val
  FROM (
    SELECT h.*,
           ROW_NUMBER() OVER (PARTITION BY h.effective_date, UPPER(h.burgiss_investment_guid), h.holding_guid
                              ORDER BY h.create_time DESC) AS rn
    FROM ssai_staging.ucinvest_anonymize.burgiss_holdings h
    CROSS JOIN params p
    WHERE h.product = p.product AND h.effective_date IN (p.d0, p.d1)
  )
  WHERE rn = 1
),
item AS (   -- steps 3-5: pro-rata value per company, added across every fund that holds it; missing date = 0
  SELECT h.item_key,
         MAX_BY(h.entity_name, h.effective_date)                             AS item_name,
         COUNT(DISTINCT h.fund_guid)                                         AS n_funds,
         COALESCE(SUM(CASE WHEN h.effective_date = p.d0 THEN h.val END), 0)  AS value_start,
         COALESCE(SUM(CASE WHEN h.effective_date = p.d1 THEN h.val END), 0)  AS value_end
  FROM hold h CROSS JOIN params p
  GROUP BY h.item_key
)
SELECT rank_up, rank_down, item_name, item_key, n_funds,
       value_start, value_end, change_usd, change_pct
FROM (
  SELECT i.*,
         value_end - value_start                           AS change_usd,
         try_divide(value_end - value_start, value_start)  AS change_pct,
         ROW_NUMBER() OVER (ORDER BY value_end - value_start DESC, item_name, item_key) AS rank_up,
         ROW_NUMBER() OVER (ORDER BY value_end - value_start ASC,  item_name, item_key) AS rank_down
  FROM item i
)
WHERE rank_up <= 10 OR rank_down <= 10
ORDER BY change_usd DESC
```
Result: 20 rows, as in tables 2A and 2B.

**SQL data returned:**

| rank_up | rank_down | item_name | item_key | n_funds | value_start | value_end | change_usd | change_pct |
|---|---|---|---|---|---|---|---|---|
| 1 | 12919 | Tuno Logistics | 85B28C7D-E5BA-47CA-B98E-C9E856DF6132 | 1 | 2,392,966,918.69 | 3,920,426,527.95 | 1,527,459,609.27 | 0.6383 |
| 2 | 12918 | Shethen Davoth Opportunities | 7E3FD874-38E3-42A8-9CCF-A31FC533F7E4 | 7 | 2,006,922,338.27 | 3,455,959,386.65 | 1,449,037,048.38 | 0.7220 |
| 3 | 12917 | Gohio Skuzol Fund | 13AD3B64-42A6-4A39-A2C5-80F0B782F50E | 1 | 0.00 | 590,580,569.88 | 590,580,569.88 | null |
| 4 | 12916 | Dratro Ciobre Partners | B2448183-F954-4BA0-8E46-2C69065B5BE7 | 5 | 0.00 | 574,702,349.84 | 574,702,349.84 | null |
| 5 | 12915 | Peplepre Tejaim Growth Partners | 9D890A48-798B-48BD-84B0-CC085B69367D | 1 | 0.00 | 486,680,001.48 | 486,680,001.48 | null |
| 6 | 12914 | Drioskazior Cotror Fund | 862A72DF-6E3C-41C0-BF28-461740056D5C | 5 | 302,473,613.32 | 682,247,147.05 | 379,773,533.73 | 1.2556 |
| 7 | 12913 | Plenai Brands | DF616F59-156B-4865-A668-B1159F3A1EE4 | 1 | 637,734,281.62 | 953,574,734.30 | 315,840,452.68 | 0.4953 |
| 8 | 12912 | Sasoste Logistics | BD113EB5-34D3-47D9-8C6E-57B8718A3FD6 | 2 | 26,641,234.14 | 285,117,142.46 | 258,475,908.33 | 9.7021 |
| 9 | 12911 | Plochas Kliotun Holdings | 065D8E9B-AD84-4753-BD95-63436205B6CD | 3 | 673,687,013.16 | 918,826,780.77 | 245,139,767.62 | 0.3639 |
| 10 | 12910 | Mebre Logistics | 14B042F4-E48F-404B-B44C-0C17369D85F3 | 1 | 656,017,237.42 | 890,161,659.79 | 234,144,422.37 | 0.3569 |
| 12910 | 10 | Fiotel Technologies | A552956D-BCE4-42F6-8017-918C111C6F2C | 1 | 208,516,551.73 | 0.00 | -208,516,551.73 | -1.0000 |
| 12911 | 9 | Saweki Health | 27B5234D-5BAC-448F-81CD-45B7C86CA8FC | 2 | 737,638,815.82 | 480,456,743.55 | -257,182,072.26 | -0.3487 |
| 12912 | 8 | Lododor Drajur Opportunities | 315A8FBD-237B-4787-824C-CA3226540C09 | 2 | 323,085,655.46 | 288,362.72 | -322,797,292.74 | -0.9991 |
| 12913 | 7 | Neflain Industries | 5B933C92-9118-4E7B-9CDE-ED34C2135D40 | 3 | 357,463,646.51 | 376,382.45 | -357,087,264.06 | -0.9989 |
| 12914 | 6 | Drepi Media | 4967A163-6169-4B67-9EF1-60E09F32C80B | 1 | 429,087,455.92 | 0.00 | -429,087,455.92 | -1.0000 |
| 12915 | 5 | Pliolor Media | 417B47F9-940F-4A40-93E9-1662EEF8146F | 1 | 537,081,030.18 | 0.00 | -537,081,030.18 | -1.0000 |
| 12916 | 4 | Thebraifior Health | E6D074AA-A3D2-469B-A4B5-B52B2C70091F | 1 | 580,371,269.02 | 0.00 | -580,371,269.02 | -1.0000 |
| 12917 | 3 | Prukon Brands | 10270FC3-2687-42C7-B1EA-D2F542D4FF18 | 8 | 600,966,518.87 | 0.00 | -600,966,518.87 | -1.0000 |
| 12918 | 2 | Gicox Labs | D7BD7CE0-4FE4-431B-BF25-F58F09EC84E3 | 261 | -6,595,766,867.38 | -7,671,044,167.53 | -1,075,277,300.15 | 0.1630 |
| 12919 | 1 | Flechachal Logistics | 690EE829-415C-456C-B618-78403B5088BC | 249 | 2,132,879,690.95 | 798,881,271.41 | -1,333,998,419.55 | -0.6254 |

**Step 5 - Reconciliation totals**
```sql
WITH params AS (
  SELECT 'KIPKH' AS product, DATE'2024-12-31' AS d0, DATE'2025-12-31' AS d1
),
hold AS (   -- steps 1-2: KIPKH holdings on the two dates; latest row (create_time) per fund holding per date
  SELECT effective_date,
         UPPER(burgiss_investment_guid)                           AS fund_guid,
         investment_name,
         holding_guid,
         COALESCE(entity_guid, CONCAT('holding:', holding_guid))  AS item_key,
         entity_name,
         prorata_valuation_base                                   AS val
  FROM (
    SELECT h.*,
           ROW_NUMBER() OVER (PARTITION BY h.effective_date, UPPER(h.burgiss_investment_guid), h.holding_guid
                              ORDER BY h.create_time DESC) AS rn
    FROM ssai_staging.ucinvest_anonymize.burgiss_holdings h
    CROSS JOIN params p
    WHERE h.product = p.product AND h.effective_date IN (p.d0, p.d1)
  )
  WHERE rn = 1
),
item AS (   -- steps 3-5: pro-rata value per company, added across every fund that holds it; missing date = 0
  SELECT h.item_key,
         MAX_BY(h.entity_name, h.effective_date)                             AS item_name,
         COUNT(DISTINCT h.fund_guid)                                         AS n_funds,
         COALESCE(SUM(CASE WHEN h.effective_date = p.d0 THEN h.val END), 0)  AS value_start,
         COALESCE(SUM(CASE WHEN h.effective_date = p.d1 THEN h.val END), 0)  AS value_end
  FROM hold h CROSS JOIN params p
  GROUP BY h.item_key
)
SELECT COUNT(*)                                                             AS n_items,
       SUM(value_start)                                                     AS total_start,
       SUM(value_end)                                                       AS total_end,
       SUM(value_end) - SUM(value_start)                                    AS net_change,
       SUM(CASE WHEN value_end > value_start THEN 1 ELSE 0 END)             AS n_up,
       SUM(CASE WHEN value_end < value_start THEN 1 ELSE 0 END)             AS n_down,
       SUM(CASE WHEN value_start = 0 AND value_end <> 0 THEN 1 ELSE 0 END)  AS n_new,
       SUM(CASE WHEN value_start <> 0 AND value_end = 0 THEN 1 ELSE 0 END)  AS n_exited,
       SUM(CASE WHEN value_start < 0 OR value_end < 0 THEN 1 ELSE 0 END)    AS n_negative,
       SUM(CASE WHEN n_funds > 1 THEN 1 ELSE 0 END)                         AS n_held_through_several_funds,
       SUM(CASE WHEN item_key LIKE 'holding:%' THEN 1 ELSE 0 END)           AS n_without_entity_guid,
       (SELECT COUNT(*) FROM hold)                                          AS n_rows_after_dedup
FROM item
```
Result: 12,919; 80.21B; 81.64B; +1.44B; 3,783 up; 4,936 down; 1,120 new; 1,099 exited; 117 negative; 1,320 in several funds; 0 without ID; 29,223 rows.

**SQL data returned:**

| n_items | total_start | total_end | net_change | n_up | n_down | n_new | n_exited | n_negative | n_held_through_several_funds | n_without_entity_guid | n_rows_after_dedup |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 12,919 | 80,206,509,186.87 | 81,644,468,275.24 | 1,437,959,088.37 | 3,783 | 4,936 | 1,120 | 1,099 | 117 | 1,320 | 0 | 29,223 |

**Step 6 - Name check**
```sql
WITH params AS (
  SELECT 'KIPKH' AS product, DATE'2024-12-31' AS d0, DATE'2025-12-31' AS d1
),
hold AS (   -- steps 1-2: KIPKH holdings on the two dates; latest row (create_time) per fund holding per date
  SELECT effective_date,
         UPPER(burgiss_investment_guid)                           AS fund_guid,
         investment_name,
         holding_guid,
         COALESCE(entity_guid, CONCAT('holding:', holding_guid))  AS item_key,
         entity_name,
         prorata_valuation_base                                   AS val
  FROM (
    SELECT h.*,
           ROW_NUMBER() OVER (PARTITION BY h.effective_date, UPPER(h.burgiss_investment_guid), h.holding_guid
                              ORDER BY h.create_time DESC) AS rn
    FROM ssai_staging.ucinvest_anonymize.burgiss_holdings h
    CROSS JOIN params p
    WHERE h.product = p.product AND h.effective_date IN (p.d0, p.d1)
  )
  WHERE rn = 1
),
item AS (   -- steps 3-5: pro-rata value per company, added across every fund that holds it; missing date = 0
  SELECT h.item_key,
         MAX_BY(h.entity_name, h.effective_date)                             AS item_name,
         COUNT(DISTINCT h.fund_guid)                                         AS n_funds,
         COALESCE(SUM(CASE WHEN h.effective_date = p.d0 THEN h.val END), 0)  AS value_start,
         COALESCE(SUM(CASE WHEN h.effective_date = p.d1 THEN h.val END), 0)  AS value_end
  FROM hold h CROSS JOIN params p
  GROUP BY h.item_key
)
, by_name AS (
  SELECT h.entity_name AS item_name,
         COALESCE(SUM(CASE WHEN h.effective_date = p.d0 THEN h.val END), 0) AS value_start,
         COALESCE(SUM(CASE WHEN h.effective_date = p.d1 THEN h.val END), 0) AS value_end
  FROM hold h CROSS JOIN params p
  GROUP BY h.entity_name
),
r_id AS (
  SELECT item_name, value_end - value_start AS change_usd,
         ROW_NUMBER() OVER (ORDER BY value_end - value_start DESC, item_name, item_key) AS rk
  FROM item
),
r_name AS (
  SELECT item_name, value_end - value_start AS change_usd,
         ROW_NUMBER() OVER (ORDER BY value_end - value_start DESC, item_name) AS rk
  FROM by_name
)
SELECT i.rk,
       i.item_name AS by_id_name,   ROUND(i.change_usd, 0) AS by_id_change,
       n.item_name AS by_name_name, ROUND(n.change_usd, 0) AS by_name_change,
       CASE WHEN i.item_name = n.item_name AND ABS(i.change_usd - n.change_usd) < 1
            THEN 'same' ELSE 'DIFFERENT' END                AS check_result,
       (SELECT COUNT(*) FROM item)    AS n_ids,
       (SELECT COUNT(*) FROM by_name) AS n_names
FROM r_id i JOIN r_name n ON i.rk = n.rk
WHERE i.rk <= 10
ORDER BY i.rk
```
Result: all 10 rows `same`; 12,919 IDs, 12,911 names.

**SQL data returned:**

| rk | by_id_name | by_id_change | by_name_name | by_name_change | check_result | n_ids | n_names |
|---|---|---|---|---|---|---|---|
| 1 | Tuno Logistics | 1,527,459,609 | Tuno Logistics | 1,527,459,609 | same | 12,919 | 12,911 |
| 2 | Shethen Davoth Opportunities | 1,449,037,048 | Shethen Davoth Opportunities | 1,449,037,048 | same | 12,919 | 12,911 |
| 3 | Gohio Skuzol Fund | 590,580,570 | Gohio Skuzol Fund | 590,580,570 | same | 12,919 | 12,911 |
| 4 | Dratro Ciobre Partners | 574,702,350 | Dratro Ciobre Partners | 574,702,350 | same | 12,919 | 12,911 |
| 5 | Peplepre Tejaim Growth Partners | 486,680,001 | Peplepre Tejaim Growth Partners | 486,680,001 | same | 12,919 | 12,911 |
| 6 | Drioskazior Cotror Fund | 379,773,534 | Drioskazior Cotror Fund | 379,773,534 | same | 12,919 | 12,911 |
| 7 | Plenai Brands | 315,840,453 | Plenai Brands | 315,840,453 | same | 12,919 | 12,911 |
| 8 | Sasoste Logistics | 258,475,908 | Sasoste Logistics | 258,475,908 | same | 12,919 | 12,911 |
| 9 | Plochas Kliotun Holdings | 245,139,768 | Plochas Kliotun Holdings | 245,139,768 | same | 12,919 | 12,911 |
| 10 | Mebre Logistics | 234,144,422 | Mebre Logistics | 234,144,422 | same | 12,919 | 12,911 |

**Step 7 - Currency check**
```sql
WITH raw AS (
  SELECT COALESCE(entity_guid, CONCAT('holding:', holding_guid)) AS item_key,
         holding_base_currency AS ccy
  FROM ssai_staging.ucinvest_anonymize.burgiss_holdings
  WHERE product = 'KIPKH' AND effective_date IN (DATE'2024-12-31', DATE'2025-12-31')
),
item AS (
  SELECT item_key, COUNT(DISTINCT ccy) AS n_ccy, COUNT_IF(ccy IS NULL) AS rows_without_ccy
  FROM raw
  GROUP BY item_key
)
SELECT COUNT(*)                   AS n_items,
       COUNT_IF(n_ccy > 1)        AS items_in_several_currencies,
       SUM(rows_without_ccy)      AS rows_without_currency,
       (SELECT CONCAT_WS(', ', SORT_ARRAY(COLLECT_SET(ccy))) FROM raw) AS base_currencies
FROM item
```
Result: 12,919 companies; 0 in several currencies; 0 rows without currency; only USD.

**SQL data returned:**

| n_items | items_in_several_currencies | rows_without_currency | base_currencies |
|---|---|---|---|
| 12,919 | 0 | 0 | USD |

**Step 8 - Tuno Logistics by fund**
```sql
WITH params AS (
  SELECT 'KIPKH' AS product, DATE'2024-12-31' AS d0, DATE'2025-12-31' AS d1
),
hold AS (   -- steps 1-2: KIPKH holdings on the two dates; latest row (create_time) per fund holding per date
  SELECT effective_date,
         UPPER(burgiss_investment_guid)                           AS fund_guid,
         investment_name,
         holding_guid,
         COALESCE(entity_guid, CONCAT('holding:', holding_guid))  AS item_key,
         entity_name,
         prorata_valuation_base                                   AS val
  FROM (
    SELECT h.*,
           ROW_NUMBER() OVER (PARTITION BY h.effective_date, UPPER(h.burgiss_investment_guid), h.holding_guid
                              ORDER BY h.create_time DESC) AS rn
    FROM ssai_staging.ucinvest_anonymize.burgiss_holdings h
    CROSS JOIN params p
    WHERE h.product = p.product AND h.effective_date IN (p.d0, p.d1)
  )
  WHERE rn = 1
)
SELECT h.fund_guid,
       MAX(h.investment_name)                                                AS fund_name,
       COALESCE(SUM(CASE WHEN h.effective_date = p.d0 THEN h.val END), 0)    AS value_start,
       COALESCE(SUM(CASE WHEN h.effective_date = p.d1 THEN h.val END), 0)    AS value_end,
       COALESCE(SUM(CASE WHEN h.effective_date = p.d1 THEN h.val END), 0)
         - COALESCE(SUM(CASE WHEN h.effective_date = p.d0 THEN h.val END), 0) AS change_usd
FROM hold h
CROSS JOIN params p
WHERE h.item_key = '85B28C7D-E5BA-47CA-B98E-C9E856DF6132'
GROUP BY h.fund_guid
ORDER BY change_usd DESC
```
Result: 1 row: Grapla Neska Partners/KIPKH, 2.39B to 3.92B (+1.53B).

**SQL data returned:**

| fund_guid | fund_name | value_start | value_end | change_usd |
|---|---|---|---|---|
| 032FD7D3-A1B8-42D9-8B5C-120E52861B8B | Grapla Neska Partners/KIPKH | 2,392,966,918.69 | 3,920,426,527.95 | 1,527,459,609.27 |

**Step 9 - Solovis coverage context**
```sql
SELECT effective_date, COUNT(*) AS n_investments, SUM(nav) AS solovis_total_nav
FROM ssai_staging.ucinvest_anonymize.solovis_snapshot
WHERE product = 'KIPKH' AND effective_date IN (DATE'2024-12-31', DATE'2025-12-31')
GROUP BY effective_date
ORDER BY effective_date
```
Result: 2024-12-31: 515 rows, 330.49B. 2025-12-31: 353 rows, 382.72B.

**SQL data returned:**

| effective_date | n_investments | solovis_total_nav |
|---|---|---|
| 2024-12-31 | 515 | 330,489,356,479.62 |
| 2025-12-31 | 353 | 382,715,997,622.60 |

**Step 10 - Fund names behind Shethen Davoth Opportunities**
```sql
SELECT effective_date, COUNT(DISTINCT UPPER(burgiss_investment_guid)) AS n_fund_guids, COUNT(DISTINCT investment_name) AS n_fund_names, CONCAT_WS(' | ', SORT_ARRAY(COLLECT_SET(investment_name))) AS funds, SUM(prorata_valuation_base) AS value
FROM ssai_staging.ucinvest_anonymize.burgiss_holdings
WHERE product = 'KIPKH' AND effective_date IN (DATE'2024-12-31', DATE'2025-12-31') AND entity_guid = '7E3FD874-38E3-42A8-9CCF-A31FC533F7E4'
GROUP BY effective_date
ORDER BY effective_date
```
Result: 2024-12-31: 6 IDs, 6 names. 2025-12-31: 7 IDs, 6 names.

**SQL data returned:**

| effective_date | n_fund_guids | n_fund_names | funds | value |
|---|---|---|---|---|
| 2024-12-31 | 6 | 6 | Lujor Niflath Investors III/KIPKH; Plani Cemul Equity Fund/KIPKH; Plaplos Wioproth Capital Partners/KIPKH; Skodril Bropom Growth Partners/KIPKH; Stoshin Susoth Equity Fund/Kaiskai Neton Equity Fund I/KIPKH; Tramas Browir Growth Partners/KIPKH | 2,006,922,338.27 |
| 2025-12-31 | 7 | 6 | Lujor Niflath Investors III/KIPKH; Plani Cemul Equity Fund/KIPKH; Plaplos Wioproth Capital Partners/KIPKH; Skodril Bropom Growth Partners/KIPKH; Stoshin Susoth Equity Fund/Kaiskai Neton Equity Fund I/KIPKH; Tramas Browir Growth Partners/KIPKH | 3,455,959,386.65 |
