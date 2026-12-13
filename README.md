# India General Election Results Analysis – 2024 (Lok Sabha)

![Power BI](https://img.shields.io/badge/BI-Power%20BI-yellow)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query%20(M)-green)
![DAX](https://img.shields.io/badge/Analytics-DAX-blue)

## 1. Project Overview & Business Problem
An interactive, multi-page **Power BI Business Intelligence dashboard** analyzing the **2024 Indian General Election (Lok Sabha)** results across all **543 parliamentary constituencies** (Voting: 19 Apr – 01 Jun 2024 | Counting: 04 Jun 2024).

The objective of this project is to transform raw, multi-party electoral records into a structured, executive-ready reporting solution that answers key political and demographic questions at national, state, and constituency levels.

---

## 2. Tools & Techniques Used
- **Power Query (ETL & Data Transformation):**
  - Cleaned and standardized candidate, party, and constituency names across 543 constituencies.
  - Mapped individual regional and national parties into their respective political alliances (**NDA**, **I.N.D.I.A.**, and **Others**).
  - Created custom conditional columns to rank candidate positions (**Winner**, **Runner-Up**, **2nd Runner-Up**) and separate **EVM Votes** vs. **Postal Votes**.
- **Data Modeling:**
  - Built a clean relational data model connecting constituency metadata, party-alliance mappings, and candidate vote tallies for fast cross-filtering.
- **DAX (Data Analysis Expressions):**
  - Created custom measures for **Total Seats**, **% of Alliance Seats**, **Total Votes**, **EVM vs. Postal Vote Split**, **Victory Margin**, and **Candidate Vote Share %**.
  - Built dynamic card titles and KPI metrics that update automatically based on State and Constituency slicer selections.
- **Dashboard UX & Storytelling:**
  - Designed a **6-page interactive report** with custom navigation buttons, bookmarks, dynamic slicers, geospatial maps, and conditional data bars.

---

## 3. Dashboard Pages & Analytical Breakdown

1. **Navigation Home Screen:** Custom landing page allowing users to jump directly to Overview, State Demographics, Political Landscape, or Constituency Analysis.
2. **Overview Analysis:** National seat tally (**NDA: 292 [54%]**, **I.N.D.I.A.: 234 [43%]**, **Others: 17 [3%]**) along with seat distribution across **14 NDA parties** and **20 I.N.D.I.A. parties**.
3. **State Demographics Analysis:** Geospatial filled maps and bubble maps displaying majority alliances by state and constituency-level winning parties across India.
4. **Political Landscape by State:** Interactive state-level breakdown (e.g., *Maharashtra: I.N.D.I.A. 30, NDA 17, Others 1*) with party-wise seat share donut charts and summary tables.
5. **Constituency Analysis:** Detailed drill-down displaying **Total Votes**, **EVM Votes**, **Postal Votes**, **Total Candidates**, and podium cards for **Winner**, **Runner-Up**, and **2nd Runner-Up** with exact vote shares.
6. **Details Grid:** Searchable tabular view of all 543 constituencies featuring conditional data bars for **Total Votes** and **Victory Margins**.

---

## 4. Key Insights Uncovered
- **National Seat Distribution:** Out of **543 constituencies**, the **NDA Alliance won 292 seats (54%)** led by BJP (240), TDP (16), and JD(U) (12), while the **I.N.D.I.A. Alliance secured 234 seats (43%)** led by INC (99), SP (37), AITC (29), and DMK (22).
- **State-Level Coalition Dynamics:** State-wise filtering highlights sharp regional variations—for example, in Maharashtra (48 seats), the I.N.D.I.A. alliance won 30 seats compared to 17 for NDA.
- **Constituency Competitiveness:** Constituency cards and margin data bars clearly distinguish landslide victories from close multi-cornered contests.

---

## 5. Dashboard Preview

### 1. Navigation Home Screen
![Navigation Home](01_landing_page.png)

### 2. National Overview Analysis
![Overview Analysis](02_overview_analysis.png)

### 3. State Demographics & Geospatial Distribution
![State Demographics](03_state_demographics.png)

### 4. Political Landscape by State
![Political Landscape](04_political_landscape.png)

### 5. Constituency-Level Podium Analysis
![Constituency Analysis](05_constituency_analysis.png)

### 6. Complete Constituency Details Grid
![Details Grid](06_details_grid.png)

---

## 6. Repository Files
```text
India-General-Election-2024-Analysis/
├── India_Election_2024_Dashboard.pbix   # 6-page interactive Power BI report
├── election_results_2024.csv            # Dataset used for the report
├── 01_landing_page.png                  # Navigation home screen
├── 02_overview_analysis.png             # National alliance & party overview
├── 03_state_demographics.png            # Geospatial India maps
├── 04_political_landscape.png           # State-wise drill-down view
├── 05_constituency_analysis.png         # Winner vs. Runner-up cards
├── 06_details_grid.png                  # Full tabular results grid
└── README.md                            # Project documentation
