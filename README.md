# Cricket Data Analytics - ICC Men's T20 World Cup 2022 🏏

![Power BI](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-4C72B0?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

---

## 1. Project Overview

This **Cricket Data Analytics** project analyzes the **ICC Men's T20 World Cup 2022** tournament played in Australia using **Power BI**, **Python (Pandas, NumPy, Matplotlib, Seaborn)**, and **SQLite**.

It covers **45 scheduled matches**, **16 participating teams**, **213 unique players**, **699 batting innings**, and **500 bowling spells**, transforming raw scorecard JSON data into a clean **Star Schema** data model, automated ETL scripts, relational SQL queries, publication-grade visualizations, and an interactive Power BI dashboard designed to select the **Best Final Playing XI**.

> **Power BI Users**: To interact with the multi-page Power BI dashboard, download [`dashboards/T20 Analytics Dashboard.pbix`](dashboards/T20%20Analytics%20Dashboard.pbix) and open it locally in **Microsoft Power BI Desktop**.

---

## 2. Steps Involved in the Project

1. 📝 **Requirement Scoping** — Defined selection archetypes (Power Hitters/Openers, Anchors, Finishers, All-Rounders, Specialist Fast Bowlers) and tournament KPIs.
2. 🌐 **Data Collection** — Structured match results, batting scorecards, bowling spells, and player profiles collected from ESPNcricinfo (`data/raw/`).
3. 🧹 **Data Cleaning & Preprocessing in Pandas** — Removed unicode scraping artifacts, separated `(c)` captain flags, deduplicated 219 raw player records down to 213 unique profiles, and cast string metrics to numeric types (`src/data_cleaning.py`).
4. 🪄 **Data Transformation & Star Schema Modeling** — Built normalized dimension (`matches_cleaned.csv`, `players_cleaned.csv`) and fact (`batting_summary_cleaned.csv`, `bowling_summary_cleaned.csv`) tables (`data/processed/`).
5. 🗄️ **SQL Analytics Engine** — Loaded the Star Schema into SQLite (`data/processed/t20_world_cup.db`) and authored 15+ analytical queries using CTEs and window functions (`sql/analysis_queries.sql`).
6. ⚒️ **Data Modelling & DAX in Power BI** — Created 1-to-many relationships and dynamic DAX measures across 9 interactive report pages (`dashboards/T20 Analytics Dashboard.pbix`).
7. 📊 **Visual Storytelling & Reporting** — Generated 11 high-resolution (300 DPI) Matplotlib/Seaborn charts (`outputs/charts/`) and an executive summary report (`outputs/reports/`).

---

## 3. Architecture & Repository Structure

```
       Raw JSON Scorecards (ESPNcricinfo)
                       │
                       ▼
         Automated Python ETL Pipeline
     (src/data_processing.py & src/data_cleaning.py)
                       │
                       ▼
           Relational Star Schema (SQLite)
     ├── dim_match_summary    ├── fact_bating_summary
     └── dim_players          └── fact_bowling_summary
                       │
     ┌─────────────────┴─────────────────┐
     ▼                                   ▼
SQL Analytics Suite             Python Charts & Notebooks
(sql/analysis_queries.sql)      (notebooks/ & outputs/charts/)
     │                                   │
     └─────────────────┬─────────────────┘
                       ▼
        Interactive Power BI Dashboard
     (dashboards/T20 Analytics Dashboard.pbix)
```

```
T20-World-Cup-Data-Analysis/
│
├── dashboards/
│   ├── T20 Analytics Dashboard.pbix   # 9-page interactive Power BI report
│   └── README.md                      # Star Schema diagram & DAX documentation
│
├── data/
│   ├── raw/                           # Original JSON datasets & raw CSV backups
│   ├── processed/                     # Cleaned CSVs + t20_world_cup.db (SQLite)
│   └── README.md                      # Data dictionary & ERD
│
├── notebooks/
│   ├── 01_data_exploration.ipynb      # Initial profiling & anomaly detection
│   ├── 02_data_cleaning.ipynb         # Preprocessing & pipeline validation
│   ├── 03_data_analysis.ipynb         # Statistical KPIs & rankings
│   └── 04_data_visualization.ipynb    # Visual storytelling
│
├── src/
│   ├── data_processing.py             # JSON extraction & match_id mapping
│   ├── data_cleaning.py               # Cleaning pipeline & feature engineering
│   ├── analysis.py                    # Statistical metrics & aggregators
│   ├── visualization.py               # Generates all 11 charts (300 DPI)
│   └── sql_runner.py                  # SQLite database builder & query runner
│
├── outputs/
│   ├── charts/                        # 11 publication-grade PNG charts
│   └── reports/                       # Executive summary markdown report
│
├── sql/
│   └── analysis_queries.sql           # 15+ production SQL queries
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## 4. Key Insights (Verified from Dataset)

- **Headline Volume**: **11,169 runs**, **515 wickets**, **909 fours**, **331 sixes**, and **3,822 dot balls** across **41 completed matches** (45 scheduled; 3 abandoned, 1 no-result). **50.34%** of all runs came from boundaries.
- **Defending vs. Chasing**: Teams batting first won **56.1% (23 of 41)** of completed fixtures. **Sydney (SCG)** and **Adelaide Oval** showed a **71.4%** defending win rate, while **Perth Stadium** favored chasing teams (**60%**).
- **Top Run-Scorers**:
  - **Virat Kohli (India)**: **296 runs** (Avg **98.67**, SR **136.41**) — Golden Bat winner.
  - **Max O'Dowd (Netherlands)**: **242 runs** (Avg **34.57**, SR **112.56**).
  - **Suryakumar Yadav (India)**: **239 runs** (Avg **59.75**, tournament-best SR **189.68**).
- **Top Wicket-Takers**:
  - **Wanindu Hasaranga (Sri Lanka)**: **15 wickets** (Econ **6.42**, Avg **13.27**).
  - **Sam Curran (England)**: **13 wickets** (Avg **11.38**, Econ **6.53**), including tournament-best **5/10 (3.4 ov)** vs Afghanistan.
  - **Bas de Leede (Netherlands)**: **13 wickets** (Avg **13.00**, Econ **7.68**).
  - **Anrich Nortje (South Africa)**: **11 wickets** at an elite economy of **5.37** and average of **8.55**.

---

## 5. Data-Driven Best Final XI & Power BI Pages

Inside [`dashboards/T20 Analytics Dashboard.pbix`](dashboards/T20%20Analytics%20Dashboard.pbix), the analysis evaluates players across **9 dedicated report pages**:
`Power Hitters / Openers` • `Anchors / Middle Order` • `Finisher / Lower Order Anchor` • `All Rounders / Lower Middle Order` • `Specialist Fast Bowlers / Tail End` • `Final 11` • `Batters Details` • `All Rounder / Low` • `Bowler Details`

![Data-Driven Best Playing XI](outputs/charts/11_best_playing_xi_summary.png)

---

## 6. Visualizations Gallery

### Headline Tournament KPIs
![Headline Tournament KPIs](outputs/charts/01_tournament_overview_kpis.png)

### Top 10 Run Scorers
![Top Run Scorers](outputs/charts/02_top_run_scorers.png)

### Top 10 Wicket Takers
![Top Wicket Takers](outputs/charts/03_top_wicket_takers.png)

### Batting First vs. Chasing Analysis
![Batting First vs Chasing](outputs/charts/04_batting_first_vs_chasing.png)

### Venue-Wise Scoring Patterns (1st vs. 2nd Innings)
![Venue Wise Performance](outputs/charts/05_venue_wise_performance.png)

### Winning Margins Distribution
![Winning Margins Distribution](outputs/charts/06_team_win_margins_distribution.png)

### Batsmen Efficiency Quadrant (Strike Rate vs. Average)
![Strike Rate vs Average](outputs/charts/07_boundary_strike_rate_analysis.png)

### Best Bowling Match Figures
![Best Bowling Figures](outputs/charts/08_best_bowling_figures.png)

### Squad Roles & Batting Style Distribution
![Player Roles Distribution](outputs/charts/09_player_roles_distribution.png)

### Highest Team Innings Totals
![Highest Team Totals](outputs/charts/10_highest_team_totals.png)

---

## 7. Getting Started & Running Locally

```bash
# 1. Clone the repository
git clone https://github.com/jiya-08/T20-World-Cup-Data-Analysis.git
cd T20-World-Cup-Data-Analysis

# 2. Create & activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the end-to-end pipelines
python src/data_cleaning.py
python src/analysis.py
python src/visualization.py
python src/sql_runner.py
```

---

## 8. Author

- **Author**: Jiya Joshi
- **GitHub**: [@jiya-08](https://github.com/jiya-08)
- **Repository**: [T20-World-Cup-Data-Analysis](https://github.com/jiya-08/T20-World-Cup-Data-Analysis)
- **Skills**: Power BI (DAX & Star Schema), Python (Pandas, NumPy, Matplotlib, Seaborn), SQL (SQLite), Data Cleaning & Storytelling
