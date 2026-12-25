# Codveda Data Analysis Internship: Projects

Completed by **Farhan Rahman Fahim** as part of the Data Analysis Internship at Codveda Technologies (Dec 2026).
Tools: Python (pandas, matplotlib, seaborn, scikit-learn, statsmodels) and Power BI.

## Repository structure

```
├── data/                      raw CSV files
│   └── cleaned/               cleaned files produced in Level 1
├── level1_basic/
│   ├── L1_T1_data_cleaning.ipynb
│   ├── L1_T2_eda.ipynb
│   └── images/
├── level2_intermediate/
│   ├── L2_T1_regression.ipynb
│   ├── L2_T2_time_series.ipynb
│   └── images/
└── level3_advanced/
    ├── L3_T1_classification.ipynb
    ├── sentiment_dashboard.pbix (Power BI file)
    └── images/
```

## Tasks completed

| Level | Task | Dataset | Notebook / file |
|---|---|---|---|
| 1 | Data Cleaning and Preprocessing | Sentiment, Stock prices, Iris | `L1_T1_data_cleaning.ipynb` |
| 1 | Exploratory Data Analysis | Boston housing | `L1_T2_eda.ipynb` |
| 2 | Regression Analysis | Boston housing | `L2_T1_regression.ipynb` |
| 2 | Time Series Analysis | AAPL stock prices | `L2_T2_time_series.ipynb` |
| 3 | Predictive Modeling (Classification) | Iris | `L3_T1_classification.ipynb` |
| 3 | Power BI Dashboard | Sentiment (cleaned) | `sentiment_dashboard.pbix` |

## Summary of each task

### Level 1, Task 1: Data Cleaning
- **Sentiment data:** removed leftover index columns, stripped hidden whitespace (which had hidden 22 duplicate posts), converted timestamps to datetime, standardized country names, and grouped 191 emotion labels into Positive / Negative / Neutral. Rows: 732 to 710.
- **Stock data:** filled 27 missing open/high/low values with that day's close and fixed one row where high was below low.
- **Iris data:** removed 3 duplicate rows (150 to 147).

### Level 1, Task 2: Exploratory Data Analysis
Summary statistics, histograms, boxplots, scatter plots and a correlation heatmap on the housing data. Rooms (`RM`) correlates +0.70 with house value and `LSTAT` correlates -0.74. House values are capped at 50.

### Level 2, Task 1: Regression
Simple linear regression predicting house value from rooms (80/20 split). Each extra room is associated with about $9,350 higher value. R-squared is 0.37 and MSE is 46.14, a moderate fit that leaves room to improve with more features.

### Level 2, Task 2: Time Series
AAPL daily closing price (2014 to 2017) with trend / seasonality / residual decomposition and 20-day and 50-day moving averages. The price shows a strong upward trend; seasonality is weak.

### Level 3, Task 1: Classification
Logistic Regression, Decision Tree and Random Forest on the Iris data, compared on accuracy, precision, recall and F1-score, with grid search on the Random Forest. Random Forest scored best at 96.7% accuracy; tuning did not improve the test score. The test set is only 30 rows, so differences are small.

### Level 3, Task 2: Power BI Dashboard
**Dashboard file:** `sentiment_dashboard.pbix` in this folder (open in Power BI Desktop; publishing requires a work/school Power BI account).

![Dashboard](level3_advanced/images/dashboard.png)

**Overview:** The dashboard analyses 710 social media posts across Facebook, Instagram and Twitter from 33 countries (2010 to 2023). Engagement is likes plus retweets. Slicers for Platform, Sentiment and Year update every visual.

**Key findings**
- **Mostly positive:** about 60% of posts are Positive, about 25% Negative and about 14% Neutral. The top emotions are Positive, Joy and Excitement.
- **Activity grew sharply:** only 3 to 4 posts a year in 2010 to 2014, rising through 2022 and jumping in 2023 (287 posts, about 40% of the data).
- **Instagram leads on engagement, narrowly:** 67.9 vs 62.8 (Facebook) and 62.5 (Twitter).
- **Concentrated in a few countries:** the United States (184), United Kingdom (140) and Canada (131) hold about 64% of posts.

**Limitations:** 2023 dominates the data, so the end-of-period spike mostly reflects how the data was collected. The sample is small and the 3-class grouping of emotions was a judgement call.

## How to run
1. Install: `pip install pandas numpy matplotlib seaborn scikit-learn statsmodels`
2. Keep the folder layout above, so notebooks can find `../data/`.
3. Run `L1_T1_data_cleaning.ipynb` first, since later notebooks use the cleaned files in `data/cleaned/`.

#CodvedaInternship #CodvedaTech #Codveda #CodvedaJourney #CodvedaProjects
