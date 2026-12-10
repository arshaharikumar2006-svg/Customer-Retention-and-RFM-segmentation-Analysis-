# Customer-Retention-and-RFM-segmentation-Analysis-
Analysis of 1M+ retail transactions (Dec 2009 – Dec 2011) to identify valuable customers,
measure retention and find customers at risk of leaving. Built as my main data analytics
internship project at Luminar Technolab.

**Tools:**  SQL · Python (pandas) · Power BI (DAX)

## Business problem
Which customers generate the most value, how many keep coming back, and which customers
are at risk of leaving, so that retention spending can be targeted where it matters?

## Dataset
[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine
Learning Repository (licensed CC BY 4.0). It contains 1,067,371 transactions of a UK-based online
gift retailer, split across two sheets. The raw data is not included in this repository because of its size.

## Workflow
| Step | Tool | What I did |
|---|---|---|
| 1 | Python | Combined both sheets, cleaned the data, built RFM scores, cohort retention and churn flag |
| 2 | SQL | KPIs, monthly trends, RFM with `NTILE`, cohort retention (CTEs and window functions) |
| 3 | Power BI | 3-page interactive dashboard with DAX measures and slicers |

## Data cleaning
| Issue | Action |
|---|---|
| Two sheets overlap in December 2010, plus duplicate rows | Removed duplicates |
| About 23% of rows have no Customer ID | Excluded (customers cannot be tracked) |
| Cancellations, zero or negative quantity or price | Removed from the sales base |
| Non-product codes (POST, AMAZONFEE, etc.) | Removed |

**Result:** 1,067,371 raw rows → 776,840 clean rows, 5,853 customers, £17.08M revenue.

 ## Key findings
- **Revenue:** £17.08M from 36,613 orders; average order value £466.56; 72.3% of customers ordered more than once
- **Concentration:** Champions are 22.5% of customers but generate 68.8% of revenue; the top 20% of customers generate 77%
- **At risk:** 682 high-value customers (At Risk and Can't Lose Them) have not bought recently
- **Retention:** only about 20% of new customers buy again the following month; cohorts that start in September–October retain best
- **Seasonality:** revenue peaks in November; the UK accounts for about 84% of revenue


## Method
- **RFM:** Recency (days since last purchase, snapshot date 10 Dec 2011), Frequency (number of orders),
  Monetary (total spend), each scored 1–5 by quintile and mapped to 10 segments
- **Churn:** no purchase in the last 90 days
- **Cohort retention:** share of each first-purchase month's customers still buying in later months


## Dashboard
**Overview**
![Overview](powerbi/screenshots/overview.png)

**RFM Analysis**
![RFM](powerbi/screenshots/rfm.png)

**Cohort Analysis**
![Cohort](powerbi/screenshots/cohort.png)



## Recommendations
| Segment | Action |
|---|---|
| Champions | Loyalty rewards, early access, referral offers |
| Potential Loyalists | Second- and third-purchase incentives |
| New Customers | Welcome email series and a first-reorder offer |
| At Risk / Can't Lose Them | Win-back campaign with a personal offer |
| Hibernating / Lost | Low-cost reactivation email, then stop |

Run retention campaigns in September–October, before the November peak.

## Repository structure
```
├── README.md
├── notebooks/retail_rfm_analysis.ipynb
├── sql/                      # KPI, RFM and cohort queries
├── data/                     # rfm_segments.csv, cohort_retention.csv
├── powerbi/                  # dashboard file and screenshots
└── report/                   # project report (PDF)
```

## Limitations
- Customers without an ID (about 23% of rows) are excluded
- Cancellations were removed rather than netted against the original orders. Two bulk orders
  (80,995 and 74,215 items) were cancelled minutes after being placed, so revenue is overstated
  by about £245K (1.4%)
- The churn definition (90 days) is an assumption, and the data ends on 9 Dec 2011, just after the peak season
- The December 2009 cohort includes customers who had bought before the data starts
- SQL was written and tested in SQLite (Google Colab); it uses CTEs and window functions that carry over
  to MySQL with minor date-function changes

## Future work
Customer lifetime value, churn prediction model, K-means clustering to compare with RFM rules,
net returns analysis, and product basket analysis.

## Author
**Arsha H R** · Data Analyst  
[LinkedIn](https://www.linkedin.com/in/arsha-hr) · [GitHub](https://github.com/arsha-hr)
