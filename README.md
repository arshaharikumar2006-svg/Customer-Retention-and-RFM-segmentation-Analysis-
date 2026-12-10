# Customer-Retention-and-RFM-segmentation-Analysis-
nalysis of 1M+ retail transactions (Dec 2009 – Dec 2011) to identify valuable customers,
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
