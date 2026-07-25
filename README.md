ULTRA-MARATHON PERFORMANCE & DEMOGRAPHIC ANALYSIS | PYTHON, PANDAS & SEABORN <br>
<br>
PROJECT OVERVIEW <br>
This repository contains a large-scale data wrangling and exploratory data analysis (EDA) project evaluating ultra-marathon race results from Kaggle's "Two Centuries of Ultra-Marathon Races" dataset. Using Python, Pandas, and Seaborn, the analysis narrowed down 7.4M+ raw records to a clean 2020 USA subset (50km and 50mi events) to examine athlete speed dynamics across age, gender, distance, and seasonal weather trends. <br>
<br>
DATA WRANGLING & PIPELINE ACTIONS <br>
- Multi-Stage Scope Filtering: Reduced dataset from 7,461,195 raw rows down to 26,090 targeted records by isolating 2020 races, 50km/50mi distances, and USA-hosted events. <br>
- Feature Engineering: Engineered `athlete age` (2020 - birth year), extracted `race_month` from event dates, and mapped custom logic to derive `race_season` (Winter, Spring, Summer, Fall). <br>
- String Parsing & Cleaning: Stripped embedded country codes from race names, cleaned performance duration strings (removed trailing "h"), and standardized column schemas to snake_case. <br>
- Data Quality & Type Casting: Confirmed zero duplicate records, dropped missing age entries (~233 rows), and cast speed to `float` and age to `integer` for aggregation readiness. Final working set: 25,857 rows. <br>
<br>
KEY EXPLORATORY FINDINGS <br>
- Gender & Distance Speed Metrics: Male runners maintained higher average speeds across both distances (50km: 7.74 km/h Male vs. 7.08 km/h Female; 50mi: 7.26 km/h Male vs. 6.83 km/h Female). <br>
- Age-Curve Performance Spectrum: Peak 50-mile race performance concentrated among athletes aged 25–35 (age 29 leading at ~7.90 km/h), with a noticeable performance deceleration observed in late 50s to 60s demographics (age 60 averaging ~6.26 km/h). <br>
- Seasonal & Climate Impact: Summer consistently recorded the slowest average speeds across all distances (6.87 km/h overall / 6.51 km/h for 50mi), demonstrating the adverse impact of heat on endurance. Fall produced the fastest speeds for 50-mile events (7.51 km/h), while Winter held the highest overall race volume (11,595 entries). <br>
<br>
TECH STACK AND TOOLS USED <br>
- Environment: Jupyter Notebooks and Python <br>
- Data Wrangling & Manipulation: Pandas (Boolean Filtering, `.str.split()`, `groupby()`, `dropna()`, `query()`, `astype()`) <br>
- Statistical Data Visualization: Seaborn & Matplotlib <br>
