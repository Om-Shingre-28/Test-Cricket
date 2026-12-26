# Test Cricket Batting Analytics (1877–2019)

An interactive, two-page Power BI report analyzing historical Test cricket batting performance across 12 ICC nations and over 140 years of data. Moving beyond basic leaderboards, this dashboard evaluates **longevity vs. scoring efficiency**, **century conversion**, and **batting reliability** using custom DAX measures and transparent cohort filtering.

---

## Problem Statement
Raw career totals (such as total runs or matches played) heavily favor players with longer careers and nations that play more Test matches. This project addresses two core analytical questions:
1. **Longevity vs. Efficiency:** How do we separate high-volume accumulators from batters who consistently delivered peak scoring efficiency?
2. **Conversion & Reliability:** Among elite Test batters, who is most effective at converting half-centuries into centuries while minimizing failures (ducks)?

---

## Dashboard Previews

### Page 1: Executive Overview
*High-level career benchmarks, batting averages, milestone breakdowns, and failure rates filtered interactively by **Nationality** and **Debut Year (1877–2019)**.*

![Executive Overview]([images/page1_overview.png](https://github.com/omshingre82-ux/Test-Cricket/blob/main/Executive%20Overview.png))

**Visuals Included:**
* **KPI Cards:** `Most Runs`, `Highest Individual Score`, `Highest Average (20+ Inns)`, and `Most Not Outs`.
* **50s vs. 100s Breakdown (Top 5 Century-Makers):** Stacked column comparison of half-centuries and centuries.
* **Ducks Rate (Top 10 by Innings Played):** Tabular breakdown of matches, innings, ducks, and ducks rate among the most experienced batters.
* **Top 5 Batting Averages (Min. 20 Innings):** Horizontal bar chart ranking peak career averages with sample-size qualification.
* **All-Time Run Leaders (Top 10 by Total Runs):** Overall career volume leaders.

---

### Page 2: Efficiency & Conversion
*Analytical deep-dive into scoring efficiency, risk-reward consistency, and century conversion among elite batting cohorts.*

![Efficiency & Conversion]([images/page2_efficiency.png](https://github.com/omshingre82-ux/Test-Cricket/blob/main/Efficiency%20%26%20Conversion.png))

**Visuals Included:**
* **Milestone vs. Ducks Rate (Top 5 Century-Makers):** Clustered comparison of 50+ scoring consistency against duck failure risk.
* **Longevity vs. Efficiency: Runs & Average (Top 10 Run-Scorers):** Quadrant scatter plot (`Total Runs` vs. `Weighted Batting Avg`) with dynamic average reference lines.
* **Runs Per Innings (Top 10 Run-Scorers):** Horizontal bar chart measuring true per-innings scoring output without Not-Out inflation.
* **Century Conversion Rate (Top 10 Century-Makers):** Ranking of batters by their ability to convert 50+ scores into centuries.

---

## Data Preparation & Modeling
* **Data Cleaning (Power Query):** Removed redundant index/unnamed columns, standardized data types, and split the `Span` column into `Debut_Year` and `Last_Year` to enable historical range filtering.
* **Grain Awareness:** Used `Weighted Batting Average` and `Runs per Innings` rather than aggregating pre-calculated averages (`Sum of Ave`) or summing individual player matches (`Mat`), preventing double-counting and aggregation errors across nations.
* **Aggregation Best Practices:** Configured `Highest Individual Score` using `MAX(HS)` and formatted all volume and rate measures consistently with thousands separators and percentage precision.

---

## Filtering & Cohort Methodology
To prevent small-sample outliers (e.g., 1-match players) and tailender bowlers from distorting rate-based batting metrics, explicit cohort filters were applied and surfaced directly in visual titles:

* **Global Slicers:** Interactive filtering by `Nationality` (12 ICC Test Nations) and `Debut Year` (1877–2019).
* **Batting Average Qualification:** Evaluated using `[Weighted Batting Avg]` with a minimum threshold of **20+ Innings (`Inns >= 20`)**, ensuring statistical validity across both established and newer Test nations (such as AFG and IRE).
* **Ducks Rate Cohort:** Filtered to the **Top 10 by Innings Played** to evaluate batting failure rates among high-longevity batters rather than specialist bowlers.
* **Efficiency & Reliability Cohorts:** Scoped to **Top 10 Run-Scorers** (for `Runs vs. Average` and `Runs Per Innings`) and **Top 5 / Top 10 Century-Makers** (for `Milestone vs. Ducks Rate` and `Century Conversion Rate`).

---

## Key DAX Measures
```dax
// Weighted Batting Average (Avoids averaging or summing pre-calculated averages)
Weighted Batting Avg = 
DIVIDE(SUM('TestBatting'[Runs]), SUM('TestBatting'[Inns]) - SUM('TestBatting'[NO]), 0)

// Century Conversion Rate: % of 50+ scores converted into 100s
Conversion Rate = 
DIVIDE(SUM('TestBatting'[100]), SUM('TestBatting'[50]) + SUM('TestBatting'[100]), 0)

// Milestone Rate: % of innings resulting in a 50+ score
Milestone Rate = 
DIVIDE(SUM('TestBatting'[50]) + SUM('TestBatting'[100]), SUM('TestBatting'[Inns]), 0)

// Ducks Rate: % of innings dismissed for 0
Ducks Rate = 
DIVIDE(SUM('TestBatting'[0]), SUM('TestBatting'[Inns]), 0)

// Runs Per Innings: True scoring output per visit to the crease
Runs Per Innings = 
DIVIDE(SUM('TestBatting'[Runs]), SUM('TestBatting'[Inns]), 0)
```

---

## Key Insights
* **All-Time Benchmarks:** Sachin Tendulkar leads overall longevity and volume with **15,921 runs** (51 centuries, 68 fifties), while Don Bradman remains the ultimate statistical outlier with a **99.94** career average.
* **Elite Efficiency (Top 10 Run-Scorers):** Kumar Sangakkara leads high-volume batters in both **Runs Per Innings (53.22)** and **Milestone Rate (38.63%)**, demonstrating unmatched consistency per visit to the crease.
* **Ruthless Conversion (Top 10 Century-Makers):** Younis Khan tops the elite cohort with a **50.75% Conversion Rate**, turning more than half of his 50+ scores into centuries.
* **Peak Reliability:** Rahul Dravid stands out for batting security, recording a remarkably low **2.80% Ducks Rate** across 286 innings alongside a **34.62% Milestone Rate**.

---

## Repository Structure
```text
├── data/
│   └── test_batting_data.csv      # Raw dataset (1877–2019)
├── images/
│   ├── page1_overview.png         # Screenshot of Page 1 (Executive Overview)
│   └── page2_efficiency.png       # Screenshot of Page 2 (Efficiency & Conversion)
├── Test_Cricket_Analytics.pbix    # Interactive Power BI report
├── Test_Cricket_Report.pdf        # Exported static PDF report
└── README.md                      # Project documentation
```

## Tools Used
* **Power BI Desktop** (Data Modeling, Interactive Visuals, Quadrant Analysis)
* **Power Query** (ETL & Feature Engineering)
* **DAX** (Custom Rate, Efficiency, and Reliability Measures)
