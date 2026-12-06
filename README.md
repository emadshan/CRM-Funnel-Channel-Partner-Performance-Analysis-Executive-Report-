# Real Estate CRM Funnel & Channel Partner Analytics (Power BI)

An end-to-end Business Intelligence and Data Analytics case study evaluating sales pipeline velocity, Channel Partner (CP) efficiency, micro-market conversion performance, and Relationship Manager (RM) execution across **2,710 scheduled site visits**.

---

## 📊 Executive Overview

Using **Power Query** for ETL data cleaning and **Power BI (DAX)** for star-schema modeling and interactive visualization, this project uncovers critical conversion bottlenecks across the buyer journey—from initial visit scheduling through final property registration.

### Key Performance Indicators (KPIs)
| Metric | Value | Conversion / Benchmark |
| :--- | :---: | :--- |
| **Scheduled Visits** | `2,710` | `100.00%` (Baseline) |
| **Visits Done** | `1,759` | `64.91%` Visit Done Rate (`35.09%` No-Shows) |
| **Revisits** | `535` | `30.42%` of Completed Visits |
| **Offers Made** | `141` | `8.02%` of Completed Visits |
| **Bookings** | `133` | `4.91%` Overall Conversion (`94.33%` Offer-to-Book) |
| **Forfeited** | `33` | `24.81%` Post-Booking Forfeiture Rate |
| **Registered** | `71` | `2.62%` Overall (`53.38%` of Bookings) |

---

## 🔍 Core Analytical Findings

1. **Top-of-Funnel No-Show Leakage (`35.09%`):** `951` scheduled site visits never materialized, heavily concentrated among high-volume, unvetted Channel Partners.
2. **The Visit-to-Offer Chasm (`91.98%` Drop-Off):** Once a buyer tables an offer (`141`), **94.33%** convert to a booking (`133`). The primary mid-funnel bottleneck occurs between completed site visits (`1,759`) and formal offers (`141`).
3. **Post-Booking Attrition (`46.62%` Pipeline Risk):** Nearly 1 in 4 bookings (`33` deals, `24.81%`) is forfeited after token payment, while `29` deals (`21.80%`) remain stalled in `Agreement Pending`.
4. **Channel Partner Volume vs. Efficiency Skew:** Most CPs logged fewer than `24` visits while averaging above `15.51%` conversion, whereas top-volume CPs diluted site capacity with low-intent traffic.
5. **Locality & RM Execution Gaps:**
   - **Greater Noida** led all micro-markets with **21 Bookings (`15.79%` share)** and only **6 Forfeited** deals (`+15` net spread)—performing **250.00% higher** than **Central Noida** (`6` Bookings).
   - Across **9 Relationship Managers**, final registrations ranged from **2 to 12** (`6x` spread), while forfeitures ranged from **1 to 7**.

---

## 🧩 Channel Partner (CP) Segmentation Framework

Partners were segmented in DAX using dynamic volume, conversion rate, and closing-speed thresholds:

- **Core Stars (`Visits ≥ 30` & `Conv ≥ 15%`):** Flagship revenue drivers (`CP205`, `CP157`, `CP224`).
- **A. High Visits / Low Conv (`Visits ≥ 30` & `Conv < 10%`):** Pipeline diluters requiring pre-visit buyer qualification (`CP006`, `CP009`, `CP013`).
- **B. Fast Closers (`Avg Days to Close ≤ 7`):** High-velocity specialists suited for ready-to-move inventory (`CP001`).
- **C. Hidden High-Potential (`Visits < 15` & `Conv ≥ 20%`):** Boutique partners achieving **33.82% conversion** (`68` visits → `23` bookings, `12` registrations) ready for co-funded lead scaling.
- **Standard Active (`Conv 10%–20%`):** Steady core base maintained via automated CRM workflows (`CP004`, `CP012`, `CP014`).

---

## 🛠️ Data Engineering & Modeling Workflow

1. **Power Query ETL Cleaning:**
   - Repaired corrupted `Promoted Headers` across `Visits`, `CP_Master`, and `Properties` tables.
   - Cast text-formatted numeric columns (`revisit_count`, `Days_to_Close`, `offer_price_lakh`, `buyer_budget_lakh`, `token_amount`) to Whole/Decimal numbers.
   - Standardized text casing and trimmed whitespace on `locality` and `rm` dimensions.
   - Deduplicated primary keys (`visit_id`, `cp_id`, `property_id`) and preserved legitimate nulls on non-closed deals to prevent zero-inflation in duration metrics.
2. **Data Modeling & DAX:**
   - Built a **Star Schema** connecting `CP_Master` (`1:*`) and `Properties` (`1:*`) to the `Visits` fact table.
   - Engineered custom DAX measures for stage-to-stage conversion rates, forfeiture rates, average days to close, and dynamic CP segmentation.
3. **Interactive Dashboard & AI Insights:**
   - Built a 1-page executive dashboard featuring KPI cards, a CRM Conversion Funnel, a CP Volume-vs-Conversion Scatter Plot, a sortable CP Leaderboard, Locality/RM clustered bar charts, and Power BI Smart Narrative insights.

---

## 🚀 Strategic Recommendations (5-Point Action Plan)

1. **Scale Hidden High-Potential CPs:** Assign dedicated RM account managers and co-fund lead generation for Tier C partners (`33.82%` conv.) to add **+35 to +45 incremental bookings/quarter**.
2. **Gatekeep High-Volume / Low-Conv CPs:** Enforce mandatory budget and loan-eligibility checks prior to site visit scheduling for partners converting below `5%` (`CP006`, `CP009`, `CP013`) to cut wasted visits by **~30%**.
3. **Automated Pre-Visit Confirmation Workflow:** Deploy T-24h and T-3h WhatsApp/SMS reminders to reduce the `35.09%` no-show rate below `25%` (**+18 to +22 bookings**).
4. **7-Day Post-Booking Fast-Track Desk:** Mandate a 48-hour post-booking loan sanction & KYC checklist for bottom-quartile RMs and clear the `29` stalled `Agreement Pending` deals to cut forfeitures below `15%`.
5. **Replicate Greater Noida Playbook in Central Noida:** Align pricing-to-budget inventory matching and RM follow-up cadence in Central Noida to unlock **+8 to +12 incremental bookings**.

---

## 📁 Repository Contents
- `Executive_Summary_Report.pdf` — Exported dashboard visuals and analytical report
- `CRM_Sample_Data.xlsx` — Raw multi-table CRM dataset (`Visits`, `CP_Master`, `Properties`)
https://app.powerbi.com/view?
r=eyJrIjoiNGY2ZGVlYTQtNzllOS00MjAxLTk1ZDctMThiNmFlYTMyYzdiIiwidCI6ImUxNGU3M
2ViLTUyNTEtNDM4OC04ZDY3LThmOWYyZTJkNWE0NiIsImMiOjEwfQ%3D%3D 
