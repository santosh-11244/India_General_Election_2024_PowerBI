# India General Election Results 2024 – Power BI Analytics Dashboard

An interactive, multi-page **Power BI** business intelligence dashboard analyzing the **2024 Indian Lok Sabha General Election** across all **543 constituencies**. This project tracks alliance seat shares, party-wise performance, state-level demographics, and constituency winning margins.

---

## Dashboard Preview

### 1. Overview Analysis (National Seat Share & Alliance Breakdown)
![Overview Analysis](powerbi/OverviewAnaalysis.jpg)
* **NDA Alliance:** 277 seats (51% seat share across 11 parties, led by BJP with 240 seats)
* **I.N.D.I.A. Alliance:** 228 seats (42% seat share across 18 parties, led by INC with 99 seats and SP with 37 seats)
* **Others:** 38 seats (7% seat share)

### 2. State Demographics Analysis
![State Demographics Analysis](powerbi/Statedemograph.jpg)
* Interactive geospatial maps showing state-level alliance majority, constituency-wise winning candidates, total votes, and winning margins with drill-down tooltips.

### 3. Political Landscape For All (State & Constituency Drill-Through)
![Political Landscape](powerbi/political_lanscape.jpg)
* Dynamic state slicer allowing users to filter party-wise seat counts and seat share percentages for any state (e.g., Maharashtra: I.N.D.I.A. 30, NDA 17, Others 1).

---

## Key Features & Technical Highlights
* **Data Modeling:** Connected relational tables (`constituencywise_results`, `constituencywise_details`, `partywise_results`, `statewise_results`, and `states`) in a clean star-schema model.
* **Custom DAX Measures:** Engineered dynamic measures for total seats, alliance seat percentages, majority party flags, and winning margins (see `powerbi/Party_Alliance_DAX.txt`).
* **Interactive UX:** Built cross-page navigation buttons, dynamic state slicers, custom party logo cards, and drill-through constituency tooltips.

---

## Repository Structure
```text
├── data/          # Raw CSV datasets (constituency, party, and state results)
├── icons/         # Political party logos, leader visuals, and map assets
├── powerbi/       # Power BI report (.pbix), DAX formulas (.txt), and dashboard screenshots
├── src/           # Python data preparation scripts
└── pyproject.toml # Project configuration
```

## Tools Used
* **Power BI Desktop** (Power Query, Data Modeling, DAX, Geospatial Maps)
* **Python** (Data cleaning and preparation)
