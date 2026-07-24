# T20-WorldCup-Data-Project

- Overview
This project is an end-to-end data analytics solution built using T20 Cricket World Cup 2022 data. The goal of the project is to analyze player performances and construct the Best Playing XI using data-driven decision-making.

The solution combines data processing, modeling, DAX calculations, and interactive visualization to transform raw cricket data into actionable insights.

- Objective
- Analyze player performance across batting and bowling metrics
- Categorize players based on their roles in a cricket team
- Build an interactive dashboard for comparison and filtering
- Select the optimal Playing XI based on statistical performance

Dashboard Features
- Player Role Segmentation
  Players are categorized into:
  - Power Hitters / Openers
  - Anchors / Middle Order
  - Finishers
  - All-Rounders
  - Specialist Bowlers
  This segmentation helps in maintaining team balance and role-specific evaluation.
- Key Performance Metrics
  Custom metrics were created using DAX (Data Analysis Expressions):
  - Batting KPIs
    - Batting Average
    - Strike Rate
    - Boundary Percentage
    - Total Runs
    - Balls Faced
  - Bowling KPIs
    - Economy Rate
    - Bowling Strike Rate
    - Wickets Taken
- Interactive Analysis
  - Dynamic filters for player comparison
  - Role-based filtering for targeted insights
  - Visual comparisons using:
    - Bar Charts
    - Scatter Plots
    - Performance Tables
   
  - Shortlisting players based on performance thresholds

- Data Processing Workflow
  - Data Collection
    - Match results
    - Batting statistics
    - Bowling statistics
    - Player information
  - Data Transformation
    - Cleaned and structured datasets using Python (Pandas)
    - Created fact and dimension tables
  - Data Modeling
    - Established relationships between datasets
    - Designed a star-schema-like structure for analysis
  - Data Visualization
    - Built interactive dashboards in Power BI
    - Implemented DAX measures for advanced analytics
 
- Tech Stack
  - Power BI – Dashboard & Visualization
  - DAX – Calculated measures & KPIs
  - Python (Pandas) – Data cleaning & preprocessing
  - Excel / CSV / JSON – Data sources

- Outcome
  - Identified top-performing players across roles
  - Built a data-driven approach to team selection
  - Demonstrated how analytics can be applied in sports decision-making

- Future Improvements
  - Incorporate machine learning models for player prediction
  - Add match condition analysis (pitch, venue, opposition)
  - Automate data pipeline using APIs

- Conclusion : 
This project highlights the power of data analytics and visualization in solving real-world problems. By combining structured data modeling with interactive dashboards, it enables objective and insight-driven team selection.




