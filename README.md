# 📊 IPL\_Dashboard — Data Analytics Project

## 📌 Project Overview

This project analyzes **Indian Premier League (IPL) data (2008–2024)** to generate detailed insights into batting, bowling, and match statistics.
The workflow integrates **PostgreSQL**, **SSMS (SQL Server Management Studio)**, and **Power BI** to store, process, and visualize the data collected from **Kaggle**.

The result is an **interactive Power BI dashboard** with insights such as:

* Strike Rate
* Batting Average
* Bowling Economy Rate
* Bowler Strike Rate
* Win/Loss patterns
* Team & player performance breakdowns (pie charts, bar charts, and tables)

---

## ⚙️ Tech Stack

* **Database**: PostgreSQL, SSMS
* **Visualization**: Power BI
* **Data Source**: Kaggle — IPL dataset (matches & deliveries) updated till 2024
* **ETL**: SQL scripts for data cleaning, transformation, and relationship mapping

---

## 📂 Dataset Details

### 1. **`matches` Table**

Contains information about each IPL match from 2008 to 2024.

| Column Name          | Description                              |
| -------------------- | ---------------------------------------- |
| `id`                 | Unique match ID                          |
| `season`             | IPL season/year                          |
| `city`               | City where the match was played          |
| `date`               | Match date                               |
| `match_type`         | League, Qualifier, Eliminator, Final     |
| `player_of_match`    | Best performer of the match              |
| `venue`              | Stadium name                             |
| `team1`              | First team in the fixture                |
| `team2`              | Second team in the fixture               |
| `toss_winner`        | Team that won the toss                   |
| `toss_decision`      | Bat or field decision                    |
| `winner`             | Match-winning team                       |
| `result`             | Win by runs/wickets/tie/no result        |
| `result_margin`      | Run or wicket margin                     |
| `method`             | Duckworth-Lewis or other methods applied |
| `umpire1`, `umpire2` | On-field umpires                         |

---

### 2. **`deliveries` Table**

Contains ball-by-ball details of every IPL match.

| Column Name        | Description                         |
| ------------------ | ----------------------------------- |
| `match_id`         | Links to `matches.id`               |
| `inning`           | Inning number                       |
| `batting_team`     | Team batting                        |
| `bowling_team`     | Team bowling                        |
| `over`             | Over number                         |
| `ball`             | Ball number within the over         |
| `batsman`          | Striker                             |
| `non_striker`      | Non-striker                         |
| `bowler`           | Bowler name                         |
| `batsman_runs`     | Runs scored by the batsman          |
| `extra_runs`       | Extras conceded                     |
| `total_runs`       | Total runs on that ball             |
| `non_boundary`     | 1 if not a boundary, else 0         |
| `is_wicket`        | 1 if a wicket fell                  |
| `dismissal_kind`   | How the batsman got out             |
| `player_dismissed` | Name of dismissed player            |
| `fielder`          | Fielder involved (if any)           |
| `extras_type`      | Type of extra (wide, no-ball, etc.) |

---

## 🔄 Data Workflow

1. **Data Collection**

   * Download IPL dataset from Kaggle (matches.csv & deliveries.csv).
   * Latest update includes IPL 2024 season.

2. **Database Setup**

   * Load CSV data into **PostgreSQL** (for main analytics) and **SSMS** (for practice & alternate analysis).
   * Create indexes for faster joins.

3. **Data Cleaning**

   * Standardize team names across seasons (e.g., "Delhi Daredevils" → "Delhi Capitals").
   * Handle null values for matches with no result.
   * Correct season formats (e.g., `2008/09`).

4. **Relationships in Power BI**

   * Connect **`matches.id` → `deliveries.match_id`**.
   * Enable one-to-many relationship for ball-by-ball aggregation.

5. **Measure Creation in Power BI**
   Examples of DAX measures:

   * **Strike Rate**:

     ```DAX
     Strike Rate = DIVIDE(SUM(deliveries[batsman_runs]) * 100, COUNTROWS(deliveries))
     ```
   * **Batting Average**:

     ```DAX
     Average = DIVIDE(SUM(deliveries[batsman_runs]), COUNTROWS(FILTER(deliveries, deliveries[is_wicket] = 1)))
     ```
   * **Economy Rate**:

     ```DAX
     Economy = DIVIDE(SUM(deliveries[total_runs]), COUNTROWS(deliveries) / 6)
     ```
   * **Bowler Strike Rate**:

     ```DAX
     Bowler SR = DIVIDE(COUNTROWS(deliveries), COUNTROWS(FILTER(deliveries, deliveries[is_wicket] = 1)))
     ```

6. **Dashboard Visualizations**

   * **Pie Charts**: Team win percentage, dismissal types.
   * **Bar/Column Charts**: Top run scorers, top wicket-takers, economy leaders.
   * **Line Charts**: Season-wise strike rate trends.
   * **Cards**: Player of the Match count, Orange/Purple Cap leaders.
   * **Filters/Slicers**: Season, Team, Player.

## 📊 Key Insights from Dashboard

* **Consistent Performers**: Top players maintain high SR & Average across multiple seasons.
* **Economy Leaders**: Certain bowlers consistently maintain <7 runs/over.
* **Win Patterns**: Teams winning the toss and batting first often have higher win rates in finals.
* **Dismissal Trends**: Caught is the most common dismissal type (\~55%).

## 📌 Future Improvements

* Add live IPL API integration for real-time updates.
* Predict match outcomes using Machine Learning models.
* More advanced visualizations (heatmaps, chord diagrams).
