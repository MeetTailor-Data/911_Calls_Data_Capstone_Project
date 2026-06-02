# 911 Emergency Calls — EDA

## Project Description
Exploratory Data Analysis on 99,492 emergency calls
from Montgomery County, Pennsylvania.
The project analyzes call patterns by reason, time,
day, month and township to identify public safety trends.

---

## Key Findings
- EMS (medical) is the most common call reason
- Friday is the busiest day for emergency calls
- Calls peak during daytime, lowest at 3-5 AM
- January has the highest monthly call volume
- Lower Merion township generates most calls
- Rush hour traffic calls clearly visible in heatmap

---

## Features
- Load and explore real world emergency call dataset
- Extract reason, hour, day, month from raw columns
- Univariate analysis of call reasons and townships
- Time series analysis by date
- Heatmap and clustermap of calls by day and hour
- Separate trend analysis per emergency reason

---

## Concepts Used

### Pandas
- read_csv, info, describe, head
- apply, lambda for feature extraction
- groupby, count, sort_values
- datetime conversion
- pivot_table for heatmap data

### Matplotlib & Seaborn
- countplot, lineplot
- heatmap, clustermap
- subplots for multiple reason plots
- tight_layout, set_theme

---

## Project Structure
911-Calls-EDA/
│
├── 911_Calls_EDA.ipynb
├── 911.csv
└── README.md

---

## How To Run

### Requirements
- Python 3.x
- Pandas, NumPy, Matplotlib, Seaborn

### Install
pip install pandas numpy matplotlib seaborn

### Steps
1. Place 911.csv in project folder
2. Open 911_Calls_EDA.ipynb
3. Run all cells top to bottom

---

## Dataset
- Source: Kaggle — Montgomery County 911 Calls
- Rows: 99,492 emergency calls
- Columns: 9 (lat, lng, desc, zip, title,
           timeStamp, twp, addr, e)

---

## Author
Meet Tailor
Data Science Learner
GitHub: https://github.com/MeetTailor-Data

---

## License
Created for learning and educational purposes only.

---

## Project Status
Completed
Last Updated: May 2026
