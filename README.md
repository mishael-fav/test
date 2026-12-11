# TaskGrid: Growth & Paid Acquisition Data Analyst | CAC & 30d Paid Conversion Diagnostic

**Project type:** Proofline Case Study (Company-Aligned Multi-Table Model)

**Reporting scope:** 3 structured tables (200 records in `final_analytical_table`) | Matured 30d Conv: 11.9% (vs 6.8% raw) | Matured CAC: $184 (45% below $336 raw)

**Business context:** The team needs to know whether rising blended CAC after scaling Paid Social reflects true channel saturation or incomplete 30-day cohort windows so that the VP of Growth can decide how to reallocate acquisition budget.

[One-Page Executive Memo](docs/executive_memo.md) | [CLEAN & SCAN SQL](sql/01_clean_framework.sql) | [Datasets](data/)

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Business Problem & Scope](#2-business-problem--scope)
- [3. Data Pipeline, Lineage & Schema](#3-data-pipeline-lineage--schema)
- [4. Executive Summary](#4-executive-summary)
- [5. Key Findings & Visual Breakdown](#5-key-findings--visual-breakdown)
- [6. Recommendations & Next Steps](#6-recommendations--next-steps)
- [7. Limitations & Open Questions](#7-limitations--open-questions)
- [8. Deliverables & Repository Structure](#8-deliverables--repository-structure)

---

## 1. Project Overview

Controlling for 30-day cohort maturity reverses 45% of TaskGrid's apparent CAC spike ($184 matured vs. $336 raw), isolating real inefficiency to Paid Social broad prospecting.

Between Oct 1 and Dec 6, 2026 (192 unique signups across Paid Search, Paid Social, and Organic), blended 30-day conversion appeared to fall to 6.8% immediately after Paid Social expanded in early November. Separating matured cohorts (>=30 days) lifts true conversion to 11.9% and proves the headline decline was mostly a measurement lag, while genuine efficiency erosion concentrated inside Paid Social Broad_Prospecting (22.4% 7-day activation vs. 46.2% on Lookalike_Teams). Capping low-activation broad prospecting and shifting weekly pacing to matured cohorts protects qualified pipeline without cutting high-converting Paid Search spend.

Built for **Paid Acquisition Lead, VP of Growth, Marketing Ops** at **TaskGrid** using **SQL, Python, Power BI, and Excel** and structured end-to-end with the **READY**, **CLEAN**, **SCAN**, **3 Insight Tiers**, and **DASH** frameworks.

**Scope & Exclusions:** KPI rates evaluate strictly on matured cohorts (N >= 30) while retaining raw baselines. Flagged signups under 30 days old (Nov 7 to Dec 6) as immature rather than deleting them.

[Back to Table of Contents](#table-of-contents)

---

## 2. Business Problem & Scope

Did rising blended CAC after scaling Paid Social in November reflect true saturation or immature 30-day cohorts?

| Core Question / Focus Area | Key Metric(s) | What This Clarifies |
| :--- | :--- | :--- |
| **Primary Decision (DASH)** | **Matured 30d Conv: 11.9% (vs 6.8% raw)** | How to reallocate Q1 Paid Acquisition budget between Paid Search and Paid Social without starving qualified pipeline. |
| **Baseline & Distortion Check** | **Matured CAC: $184 (45% below $336 raw)** | Separates statistical distortion from true performance shifts |
| **Segment & Action Trigger** | **Broad Social 7d Act: 22.4% (vs 46.2% Lookalike)** | Pinpoints where leadership should intervene first |

**Scope Boundary:** Synthetic data modeled on TaskGrid's funnel cannot observe downstream 90-day expansion revenue or self-reported attribution. Internally, validate net dollar retention by plan tier before finalizing channel caps.

[Back to Table of Contents](#table-of-contents)

---

## 3. Data Pipeline, Lineage & Schema

Raw source tables are audited and joined under the **CLEAN** framework before running **SCAN** exploratory queries.

```text
[raw_marketing_spend + raw_user_signups]
         |
         v  [CLEAN: Deduplicated 8 duplicate signup retries and standardized blank channel/campaign values.]
[final_analytical_table]
         |
         v  [SCAN EDA & DASH Aggregation]
[One-Page Executive Memo & Action Plan]
```

| Table / Dataset | Grain | Role in Project |
| :--- | :--- | :--- |
| **`final_analytical_table`** | 1 row per signup (200 rows including 8 retries) joined to attributed spend | Joined reporting table pairing user signup cohorts with spend and maturity flags. |
| **`raw_marketing_spend`** | 1 row per date x channel x campaign (140 rows) | Daily ad spend, impressions, and clicks prior to user join. |
| **`raw_user_signups`** | 1 row per signup (200 rows including 8 duplicates) | Raw signup log with 7d activation and 30d paid conversion flags. |

### Data Dictionary

| Field Name | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| **`signup_id`** | VARCHAR | Analytical field used in CLEAN & SCAN modeling | `SG-1001` |
| **`signup_date`** | DATE | Analytical field used in CLEAN & SCAN modeling | `2026-10-08` |
| **`channel`** | VARCHAR | Analytical field used in CLEAN & SCAN modeling | `Paid Social` |
| **`campaign`** | VARCHAR | Analytical field used in CLEAN & SCAN modeling | `Broad_Prospecting` |
| **`account_type`** | VARCHAR | Analytical field used in CLEAN & SCAN modeling | `Individual` |
| **`attributed_spend_usd`** | DECIMAL | Analytical field used in CLEAN & SCAN modeling | `34.84` |
| **`activated_7d`** | INTEGER | Analytical field used in CLEAN & SCAN modeling | `0` |
| **`converted_paid_30d`** | INTEGER | Analytical field used in CLEAN & SCAN modeling | `0` |

[Back to Table of Contents](#table-of-contents)

---

## 4. Executive Summary

**Controlling for 30-day cohort maturity reverses 45% of TaskGrid's apparent CAC spike ($184 matured vs. $336 raw), isolating real inefficiency to Paid Social broad prospecting.**

Between Oct 1 and Dec 6, 2026 (192 unique signups across Paid Search, Paid Social, and Organic), blended 30-day conversion appeared to fall to 6.8% immediately after Paid Social expanded in early November. Separating matured cohorts (>=30 days) lifts true conversion to 11.9% and proves the headline decline was mostly a measurement lag, while genuine efficiency erosion concentrated inside Paid Social Broad_Prospecting (22.4% 7-day activation vs. 46.2% on Lookalike_Teams). Capping low-activation broad prospecting and shifting weekly pacing to matured cohorts protects qualified pipeline without cutting high-converting Paid Search spend.

[Back to Table of Contents](#table-of-contents)

---

## 5. Key Findings & Visual Breakdown

### 5.1 Primary Visual & Metric Hierarchy (DASH)

- **Focus:** 30-Day Paid Conversion: Raw Blended vs. Matured Channels (Verified SQL breakdown across 192 unique signups (TaskGrid))
- **Findings:**
  - Matured 30d Conv: 11.9% (vs 6.8% raw)
  - Matured CAC: $184 (45% below $336 raw)
  - Broad Social 7d Act: 22.4% (vs 46.2% Lookalike)

| Segment / Period | Metric Value |
| :--- | :--- |
| **Raw Blended** | 6.8% |
| **Matured All** | 11.9% |
| **Paid Search** | 11.1% |
| **Paid Social** | 9.1% |
| **Organic Search** | 19% |

**Takeaway:** Deduplicating 8 retries and isolating matured cohorts (>=30d) lifts 30d conversion by +5.1 pp (6.8% to 11.9%) and cuts CAC by 45% ($336 to $184). True efficiency dropped after Nov 8 inside Broad_Prospecting (22.4% 7d activation vs. 46.2% Lookalike).

### 5.2 Quantified Segment Drivers (How Much, Where, and When)

- Matured vs. Raw Distortion (+5.1 pp, Nov 7 to Dec 6): Recent signups under 30 days old artificially depressed blended conversion from 11.9% to 6.8% and inflated reported CAC by $152.
- Channel Divergence (Paid Search 11.1% vs. Paid Social 9.1% matured conversion): Paid Search held steady on high-intent Team signups (~65% Team mix), whereas Paid Social scaled after Nov 8 into lower-intent Individual accounts.
- Campaign Breakdown (Broad_Prospecting 22.4% vs. Lookalike_Teams 46.2% 7-day activation): Efficiency losses concentrated inside Broad_Prospecting rather than all of Paid Social.

### 5.3 CLEAN Data Quality & Guardrail Cross-Checks

- **Solvable Issues Fixed:** Deduplicated 8 duplicate signup retries and standardized blank channel/campaign values.
- **Unsolvable Issues Flagged:** Flagged signups under 30 days old (Nov 7 to Dec 6) as immature rather than deleting them.
- **Derived Augmentations:** Added is_30d_matured boolean and cohort_month for fair cohort CAC comparison.

[Back to Table of Contents](#table-of-contents)

---

## 6. Recommendation

Reallocate Q1 acquisition spend away from underperforming broad prospecting while upgrading weekly cohort reporting so channel pacing reflects matured unit economics. First, the **Paid Acquisition Lead** should cap daily spend on Paid Social Broad_Prospecting campaigns falling below 25% 7-day activation and redirect 20-30% of that budget into Paid Search Brand/NonBrand and Lookalike_Teams. In parallel, **Marketing Ops** should deploy the deduplicated signup SQL view and update weekly executive reporting to track matured 30-day cohorts alongside 7-day activation as an early pacing signal. Over the next quarter, the **VP of Growth** should establish separate payback targets for Team versus Individual plans and refine Paid Social landing flows to qualify Team workspaces earlier in onboarding.

[Back to Table of Contents](#table-of-contents)

---

## 7. Limitations & Open Questions

1. **External / Modeled Scope:** Synthetic data modeled on TaskGrid's funnel cannot observe downstream 90-day expansion revenue or self-reported attribution. Internally, validate net dollar retention by plan tier before finalizing channel caps.
2. **Statistical Traps Monitored:** Right-Censoring (Cohort Maturity) (Signups under 30 days old have not completed their conversion window, artificially depressing raw blended rates.) | Spend Fan-Out on Joins (Joining daily campaign spend directly to user signups multiplies spend rows unless aggregated cleanly first.) | Plan Mix Shift (Simpson's Paradox) (Higher volume from lower-intent Individual accounts masks steady conversion inside high-value Team accounts.)

| Follow-Up Topic | Data / Context Needed | Why It Matters |
| :--- | :--- | :--- |
| **Internal Validation** | Production TaskGrid tables and attribution logs | Confirms exact magnitude before permanent policy changes |
| **Downstream Unit Economics** | 90-day retention, margin mix, and LTV cohorts | Ensures short-term changes maximize long-term payback |

[Back to Table of Contents](#table-of-contents)

---

## 8. Deliverables & Repository Structure

| File / Link | Purpose |
| :--- | :--- |
| [docs/executive_memo.md](docs/executive_memo.md) | One-page stakeholder memorandum following 3 Insight Tiers & DASH |
| [sql/01_clean_framework.sql](sql/01_clean_framework.sql) | CLEAN deduplication, censoring flags, and audit checks |
| [sql/02_scan_eda.sql](sql/02_scan_eda.sql) | SCAN exploratory analysis and segment performance breakdown |
| [sql/03_insight_tiers.sql](sql/03_insight_tiers.sql) | Tiered tactical vs. strategic action slicing |
| [data/](data/) | Individual raw source CSVs plus the joined Final Analytical Table |
| [handover/outreach_and_cv.md](handover/outreach_and_cv.md) | Master hiring manager outreach note and CV block |

**Tools:** SQL, Python, Power BI, and Excel, DuckDB SQL

[Back to Table of Contents](#table-of-contents)
