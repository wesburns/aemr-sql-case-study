# AEMR Forced Outage Analysis (SQL + Tableau)

**Tools:** SQL (SQLite in Google Colab), Tableau Public
**Story:** [View the Tableau story](https://public.tableau.com/app/profile/wes.burns/viz/SQLPresentation_17964868820360/AEMRStory)

## Business problem
The American Energy Market Regulator (AEMR) keeps the U.S. energy network reliable. Management saw a large number of outages across 2016 and 2017 and wanted to know what was driving them. Forced outages matter most: they are unplanned, they are the only type AEMR penalizes, and if enough providers go offline at once, demand can outrun supply.

**Goal:** find which market participants have the most forced outages, stay offline the longest and lose the most energy, so management can target them.

## Data
- `AEMR_Outage_Table`: 4,655 outage records for 2016 and 2017
- Analysis uses **approved outages only** (4,102 events)
- Fields include participant, facility, outage reason, start and end time, and energy lost (MW)

## Approach
1. Answered 10 business questions in SQL (see `AEMR_SQL_Case_Study.ipynb`)
2. Checked every SQL result against the Tableau build so the numbers match
3. Built an executive-style Tableau story: answer first, evidence second, actions last

**SQL techniques used:** GROUP BY and conditional aggregation, CTEs, CASE classification logic, date math with JULIANDAY, scalar subqueries for percent of total, and RANK() OVER (PARTITION BY) to find each participant's top outage cause.

## Key findings
- **Forced outages rose 28%** (1,264 to 1,622) while every other outage type fell. They grew from about 65% to 75% of approved outages, with the surge starting in June 2017.
- **Three of 18 participants (GW, MELK and AURICON) drive more than half of forced outages on every measure:** 55% of forced outages, 57% of days offline and 60% of energy lost.
- **Each has a different problem.** AURICON has the most outages (698) but they average under two hours. MELK and GW lose energy through fewer, longer outages, and MELK's average outage grew from under a day to more than two days.
- **Operational issues are the top cause** of forced energy lost across the market (28.5%). GW's operational issues alone account for almost 19% of all forced energy lost.

## Recommendations
- **AURICON:** reduce frequent unit trips
- **MELK:** review maintenance and restart times
- **GW:** require a corrective action plan for operational issues

## Data caveat
Outage descriptions are free text, so the same cause can be recorded different ways, and about 13% are labeled only "FO" with no detail. Standardizing cause codes would sharpen the root-cause view.

## Files
| File | What it is |
|---|---|
| `AEMR_SQL_Case_Study.ipynb` | Colab notebook with all 10 SQL queries and results |
| `README.md` | This summary |

---
Part of the Springboard Data Analytics Career Track. Data provided by Springboard for educational use.
