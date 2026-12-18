# InvestSphere Benchmark

A benchmark of AI analytics platforms on an institutional-investment use case: a pension fund's private-markets and total-plan reporting. This repo holds the test setup, the raw outputs from each platform and, in time, the comparison results.

## Platforms compared

| # | Platform | Notes |
|---|----------|-------|
| 1 | **Spheresmith** | The platform built by the team publishing this benchmark |
| 2 | **Claude** | Anthropic's Claude, run with a Gold-level skill (see below) |

## What we did

1. **Data** – We took anonymized investment data for a pension fund (plans such as KIPKH, KIDKL, AIBF and EXXTX) and loaded it into a **Databricks catalog**, `ssai_staging`.
2. **Access** – Both platforms were given access to that same catalog, so each worked from the same source data.
3. **Questions** – We prepared **8 questions** covering commitments and NAV, period returns against a benchmark, private equity multiples, IRR and look-through holdings.
4. **Runs** – Each question was run on both platforms.
5. **Benchmarking** – We collect the outputs from each platform, compare them side by side, and score them.

## Questions

Each question maps to a test case (TC) in the agreed methodology. Output files use the `Q` number.

| Q | Test case | Question |
|---|-----------|----------|
| Q1 | TC-02 | What is the total commitment and total NAV across all investments in KIPKH? |
| Q2 | TC-03 | What is KIPKH MTD, QTD, YTD, FYTD, 1Y, 3Y, 5Y, and 10Y return as of March 31, 2026 versus ACWI? Return each period in a single table. |
| Q3 | TC-04 | Which PE fund in KIPKH has the largest number of underlying portfolio companies? |
| Q4 | TC-05 | Within Solovis, show all 2021 vintage PE fund holdings for KIPKH with TVPI greater than 2x, ranked from highest to lowest TVPI. |
| Q5 | TC-10 | What is the net IRR for Preskar Brands for the period 1st April 2025 to 30th June 2025? |
| Q6 | TC-11 | What is the total NAV for all Private Equity investments as of the latest date? |
| Q7 | TC-12 | For each vintage year 2015 or later, show average TVPI and DPI for our PE fund investments. |
| Q8 | TC-13 | Which investment had the highest increase in value across the entire KIPKH portfolio on a look-through basis from December 31, 2024 to December 31, 2025? |

## Data

All source data is available here: **[InvestSphere Anonymized Data](https://growthsphereai-my.sharepoint.com/:f:/g/personal/akhil_unnikrishnan_spheresmith_ai/IgBmrhE0x7kvRJlnQWUC9en8ATPhn28VuqSaQdmxXQ4dGgo?e=1G0JPf)**

The tables are too large to store in this repo, so they are kept in that shared folder instead. If the link asks you to sign in, request access from the Spheresmith team.

The data is anonymized: plan, fund, manager and company names are generated, and the benchmark series are labelled by number (for example, ACWI is `Benchmark 3893`).

Use these tables to check any figure in an output against the source data. Note that the two platforms refer to the tables differently in their reports:

- **Claude's reports** use the source table names in `ssai_staging.ucinvest_anonymize`, for example `solovis_investments`, `solovis_snapshot`, `solovis_asset_class_monthly_perf`, `burgiss_holdings`, `burgiss_entity_characteristics` and `time_series`.
- **Spheresmith's reports** use anonymized table aliases in `ssai_staging.ucinvest_anonymized`, such as `dataset_b` to `dataset_i`, alongside `time_series`.

## Claude skill (Gold)

Claude was run with a **Gold** skill. It encodes the agreed methodology for each of the 8 test cases: the source table, filters, date rule and formula. It also sets a fixed 7-section report format: Executive Summary, Detailed Data Breakdown, Key Insights & Analysis, Calculation & Methodology, Data Context & Caveats, Conclusion, and All SQL Queries Executed. The skill queries the `ssai_staging` catalog read-only.

The skill package is in [skills/claude skills](skills/claude%20skills):

| Package | Contents |
|---------|----------|
| [Gold_V5_16-12.zip](skills/claude%20skills/Gold_V5_16-12.zip) | The Gold V5 reports for Q1 to Q8 (as of 2026-12-16); the audit of those reports (`Gold_V5_Audit_.html` and `_audit_2026-12-16/`); the report-build scripts (`_report_build/`); and a backup of the skill itself, `investsphere_gold_v4`, with `SKILL.md` and `references/queries.md` (`_skill_backup_2026-12-16/`). |

The reports in [outputs/Claude Gold](outputs/Claude%20Gold) are the latest versions. Q1, Q3, Q5 and Q6 were revised after this package was made, so they differ from the copies inside the zip.

## Outputs

Click a folder to browse the raw outputs. Each folder holds one output per question (Q1 to Q8).

| Platform | Skill level | Run | Format | Folder |
|----------|-------------|-----|--------|--------|
| Spheresmith | n/a | Run 1 | PDF | [Spheresmith outputs/Run 1](outputs/Spheresmith%20outputs/Run%201) |
| Claude | Gold | Single run | Markdown | [Claude Gold](outputs/Claude%20Gold) |

Notes:
- Files are named `Q<n>_<topic>` on both platforms, so `Q3_PE_fund_most_portfolio_companies.pdf` (Spheresmith) and `Q3_PE_fund_most_portfolio_companies.md` (Claude) answer the same question.
- Each Spheresmith PDF ends with its datasets, the SQL behind them, its decision points and its citations, including the knowledge-graph rules it applied.
- Each Claude report ends with "All SQL Queries Executed", which lists every statement it ran and the rows returned.
- Some Claude reports mention earlier versions under `_audit_2026-12-16/`. Those files are inside [Gold_V5_16-12.zip](skills/claude%20skills/Gold_V5_16-12.zip).

## Repository structure

```
.
├── README.md
├── docs/                               # Supporting documents
│   ├── Claude Gold/
│   └── Spheresmith Output/
├── skills/
│   └── claude skills/
│       └── Gold_V5_16-12.zip           # Claude Gold skill package (see above)
└── outputs/                            # Raw outputs from each platform
    ├── Spheresmith outputs/
    │   └── Run 1/                      # Q1-Q8 (PDF)
    └── Claude Gold/                    # Q1-Q8 (Markdown)
```

## Results

_Coming soon._ A scorecard and a written summary of the findings will be added here.

## About

Maintained by the team at **Spheresmith**. Spheresmith is one of the platforms being evaluated; the raw outputs are included in this repo so readers can inspect the comparison themselves.
