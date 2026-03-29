# IPL Data Analysis using Apache Spark

*A scalable, end-to-end data analysis pipeline on IPL ball-by-ball cricket data using PySpark and SparkSQL.*
---

##  Overview

This project performs large-scale analysis of **Indian Premier League (IPL)** match data using **PySpark** and **SparkSQL**. It covers the full data engineering lifecycle — from raw ingestion and cleaning to advanced feature engineering, SQL-based analytics, and visual storytelling.

The pipeline is designed to handle millions of ball-by-ball records efficiently, making it suitable for production-grade big data environments.

---

##  Business Objectives

| Objective | Description |
|-----------|-------------|
| Player Performance | Identify top-scoring batsmen and economical bowlers per season |
| Toss Impact | Analyze how winning the toss influences match outcomes |
| Venue Insights | Understand ground-wise scoring trends and pitch behaviour |
| Dismissal Analysis | Find the most frequent dismissal types across seasons |
| Team Analysis | Evaluate team performance post toss-win scenarios |

---

## Tech Stack

| Layer | Tools |
|-------|-------|
| **Big Data Processing** | Apache Spark (PySpark), SparkSQL |
| **Database / Querying** | SQL (SSMS), SparkSQL Temp Views |
| **Programming** | Python 3.x |
| **Storage(Interface)** | DBFS (Databricks File System) |
| **Visualization** | Matplotlib, Seaborn |

---

## Dataset

The dataset consists of **5 relational CSV files** sourced from DBFS:


─ Ball_By_Ball.csv      # Delivery-level match data
─ Match.csv             # Match metadata (venue, date, result)
─ Player.csv            # Player profiles and attributes
─ Player_match.csv      # Player participation per match
─ Team.csv              # Team information


---

##  Project Architecture


   DBFS / Local Files
        │
        ▼
   PySpark Ingestion
        │
        ▼
   Data Cleaning & Validation
        │
        ▼
   Feature Engineering
        │
        ▼
   SparkSQL Analysis
        │
        ▼
   Matplotlib / Seaborn Visualizations


---

##  Data Processing

**Cleaning**
- Excluded wides/no-balls; retained only valid deliveries
- Filled missing `batting_hand` / `bowling_skill` with `'unknown'`
- Normalized player names; categorized as Left/Right-Handed

**Feature Engineering**
- Total & average runs per match/innings; running totals via window functions
- High-impact ball flag (wicket or 6+ runs); win margin categories (High/Medium/Low)
- Date parts extracted from match timestamps; toss-winner-to-result flag


---

## Feature Engineering

| Feature | Description |
|---------|-------------|
|  Runs Aggregation | Total and average runs per match and innings |
|  Window Functions | Running total of runs per over using Spark window specs |
|  High-Impact Flag | Flagged deliveries resulting in a wicket or 6+ runs |
|  Date Extraction | Extracted year, month, and day from match timestamps |
|  Win Margin Category | Classified match wins as **High / Medium / Low** margin |
|  Toss Analysis | Boolean flag linking toss winner to match winner |

---

##️ Data Modeling

All DataFrames are registered as **Spark Temporary Views** to enable seamless SparkSQL querying:

python
ball_by_ball_df.createOrReplaceTempView("ball_by_ball")
match_df.createOrReplaceTempView("match")
player_df.createOrReplaceTempView("player")
player_match_df.createOrReplaceTempView("player_match")
team_df.createOrReplaceTempView("team")


---

##  SQL Analytics (SparkSQL)

The following analyses are performed using SparkSQL:

-  **Top Scoring Batsmen** — per season ranking by total runs
-  **Economical Bowlers in Powerplay** — overs 1–6 economy rate analysis
-  **Toss Impact** — win percentage for toss winners vs. toss losers
-  **Player Contribution in Wins** — impact players in winning matches
- ️ **Venue-Wise Scoring** — average first innings scores by ground
-  **Dismissal Type Frequency** — most common modes of dismissal
-  **Team Performance Post Toss Win** — team-level win rate after winning the toss

---

##  Visualizations

All charts are generated using **Matplotlib** and **Seaborn**:

| Chart | Insight |
|-------|---------|
| Bar Chart | Economical bowlers in powerplay overs |
| Pie / Bar Chart | Toss impact on match outcomes |
| Grouped Bar | Average runs scored in winning matches |
| Box Plot | Venue-wise scoring distribution |
| Count Plot | Dismissal type frequency |
| Heatmap / Bar | Team performance after winning toss |

---



##  Key Learnings

-  Handling **large-scale datasets** efficiently using PySpark RDDs and DataFrames
-  Writing optimized **SparkSQL queries** for analytical workloads
-  Applying **window functions** for running aggregations and ranking
-  Performing **data cleaning and normalization at scale**
-  Building a complete **end-to-end data analysis pipeline**

---


