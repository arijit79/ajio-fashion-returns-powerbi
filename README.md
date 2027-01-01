# AJIO Fashion Returns and Size Fit Analysis

## Overview

This is a learning portfolio project by Arijit Majumder, MBA Data Analytics graduate and fresher Data Analyst.
Industry: E-commerce fashion retail. Primary tool: Power BI. Dashboard font: Segoe UI style clean sans.

Business question: Which apparel categories lose sales to size fit returns and which recover through exchange?

## Data honesty note

The dataset is clearly labelled realistic synthetic data generated for learning.
It is not internal company data and it does not claim any real company performance.
Every insight below was computed from the included cleaned CSV with 2,400 records.

## Dashboard

![Dashboard](dashboard.png)

The dashboard uses a company inspired colour theme, KPI cards, a category bar chart,
a monthly trend, an outcome rate chart and a scatter view. It is not a plain white template.

## Key insights

| Metric | Value | Business meaning |
|---|---|---|
| Records analysed | 2,400 | Enough rows to compare categories and months with stable averages |
| Total order value inr | 1.11 crore INR | Overall scale of the analysed activity |
| Average order value inr | 4,629 INR | Typical value before skew is considered |
| Median order value inr | 4,388 INR | Midpoint record, useful beside the mean |
| Average days to return | 15.6 | Operating level of the secondary driver |
| Kept After Exchange rate | 45.5% | Share of records reaching the tracked outcome |
| Top category | Kids Fashion | Largest contributor at 21.1% of total value |
| Top segment | Late Delivery | Largest segment at 21.3% of total value |
| Peak month | April 2025 | Highest monthly total at 10.30 lakh INR |
| Correlation, value with secondary metric | 0.40 | Direction and strength of association, not causation |
| Average rating | 4.00 out of 5 | Experience quality signal in the synthetic records |

## Category summary

| Apparel Category | Records | Total value | Outcome rate |
|---|---|---|---|
| Kids Fashion | 365 | 23.39 lakh INR | 54.0% |
| Accessories | 390 | 22.31 lakh INR | 50.0% |
| Innerwear | 353 | 17.72 lakh INR | 45.0% |
| Ethnic Wear | 552 | 17.26 lakh INR | 44.0% |
| Footwear | 378 | 16.64 lakh INR | 38.1% |
| Western Wear | 362 | 13.78 lakh INR | 42.3% |

## Segment summary

| Return Reason | Records | Total value | Outcome rate |
|---|---|---|---|
| Late Delivery | 502 | 23.65 lakh INR | 43.4% |
| Size Too Small | 492 | 22.73 lakh INR | 43.9% |
| Size Too Large | 490 | 22.11 lakh INR | 46.5% |
| Quality Concern | 455 | 21.47 lakh INR | 45.7% |
| Changed Mind | 461 | 21.13 lakh INR | 47.9% |

## Process, step by step

1. Framed the business question before touching the data, so every chart answers a decision.
2. Generated clearly labelled synthetic records with a fixed random seed for reproducibility.
3. Checked missing values, duplicates, date range and numeric ranges after generation.
4. Standardised category and segment labels so grouping does not split the same label twice.
5. Created the cleaned CSV with one row per record and typed columns for order_value_inr, days_to_return and kept_after_exchange.
6. Aggregated by apparel_category to compare volume, total value, average value and outcome rate together.
7. Aggregated by return_reason to see whether segment mix explains category differences.
8. Built a monthly trend to separate steady movement from one month spikes.
9. Compared mean with median to spot skew from large records.
10. Measured correlation between order_value_inr and days_to_return and treated it as association, not proof of cause.
11. Ranked categories and segments so recommendations start where impact is largest.
12. Designed the dashboard with KPI cards first, then category, trend, outcome and scatter views.
13. Used Segoe UI style clean sans on the dashboard so this project has its own visual identity.
14. Wrote findings only from numbers computed in the included data file.
15. Added limitations and a short interview explanation so the work can be defended honestly.

## Findings and recommendations

### Finding 1: Kids Fashion leads on total value

It contributes 23.39 lakh INR, which is 21.1% of the total across 2,400 records.

Recommendation: Protect the drivers behind this category first, because small percentage gains here move the overall number most.

### Finding 2: Kids Fashion has the strongest outcome rate

Its kept after exchange rate is 54.0%, against 38.1% for Footwear.

Recommendation: Study what differs in process, mix and timing before copying the playbook to weaker categories.

### Finding 3: Late Delivery is the largest segment

It accounts for 21.3% of total value.

Recommendation: Segment level targets should reflect this weight instead of treating every segment as equal.

### Finding 4: Peak month was April 2025

Monthly value reached 10.30 lakh INR in that month.

Recommendation: Check whether seasonality, campaigns or supply explain the peak before forecasting it forward.

### Finding 5: Average value sits above the median

Mean is 4,629 INR and median is 4,388 INR, so larger records pull the average up.

Recommendation: Report median beside mean in reviews so a few large records do not hide the typical experience.

### Finding 6: Secondary metric moves with value, correlation 0.40

Average days to return is 15.6 across the dataset.

Recommendation: Treat this as association only. Test changes on a small cohort before claiming cause and effect.

### Finding 7: Overall outcome rate is 45.5%

Average rating is 4.00 out of 5 in the synthetic records.

Recommendation: Set the next improvement target from the best category rate, then track weekly with the same definition.

## Files

| File | Purpose |
|---|---|
| README.md | Project file described in the run section |
| dashboard.png | Project file described in the run section |
| data/ajio_fashion_returns_powerbi_cleaned.csv | Project file described in the run section |
| linkedin_draft.md | Project file described in the run section |
| DAX_measures.dax | Project file described in the run section |

## How to run or recreate

1. Open the cleaned CSV in the data folder and confirm the column names.
2. Recreate the KPI cards from the key insights table definitions.
3. Build the category bar chart, monthly trend, outcome rate chart and scatter view in that order.
4. Apply the colour theme and the Segoe UI style clean sans font family used on dashboard.png.
5. For SQL files, load the CSV into a table named records and run queries in order.
6. For Excel files, start on the Summary sheet, then inspect Data and Formulas Used.
7. For the Docker project, run docker compose up from the project folder, then open localhost port 8501.
8. Containers were not claimed as run during creation. The compose file is provided for local verification.

## Skills demonstrated

1. Business question framing for e-commerce fashion retail analytics.
2. Data cleaning and typed CSV preparation.
3. Aggregation by category, segment and month.
4. KPI definition with mean, median, share and outcome rate.
5. Correlation reading with honest causation limits.
6. Dashboard storytelling with colour, hierarchy and a distinct font.
7. Tool specific work in Power BI.
8. Recommendation writing tied to computed evidence.

## What I learned

1. Averages need medians beside them when large records skew the mean.
2. Category rank changes when volume, value and outcome rate are read together.
3. Monthly peaks need a seasonality check before they become forecasts.
4. A dashboard reads faster when KPI cards answer scale before charts explain mix.
5. Honest synthetic data labelling keeps a learning portfolio credible in interviews.

## Limitations

1. Synthetic data cannot prove real customer or company behaviour.
2. No cost, margin or competitor data is included, so profit conclusions are out of scope.
3. Correlation in this file does not establish cause and effect.
4. Category effects were built into generation, so real data may rank categories differently.
5. The next version should use a public dataset with a cited source and refresh the findings.

## Sixty second interview explanation

I built this e-commerce fashion retail project to answer one question: Which apparel categories lose sales to size fit returns and which recover through exchange?
I prepared 2,400 clearly labelled synthetic records, cleaned them into one typed table,
then compared category, segment and monthly views. The headline result is that
Kids Fashion contributes 21.1% of total value, while
Kids Fashion reaches a 54.0% outcome rate.
I used Power BI for the analysis layer and designed the dashboard in Segoe UI style clean sans
so the story is readable in under a minute. My recommendation is to protect the
leading category, learn from the best outcome rate, and test changes on a small
cohort before scaling, because correlation here is not proof of causation.

## Author

Arijit Majumder, fresher Data Analyst. Strongest tools: Power BI, Advanced Excel and SQL.
