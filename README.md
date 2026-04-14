# Web Marketing Dashboard — Power BI

An interactive business intelligence dashboard built in Power BI
to analyze web marketing performance across sessions, bounces,
exits, and pageviews.

## Dashboard Overview
<img width="1349" height="754" alt="Screenshot 2026-04-14 162801" src="https://github.com/user-attachments/assets/312371d7-513a-4cfc-929a-bfc55316af71" />


## Dataset
- 259,115 rows of raw web marketing data
- Date range: 2017 – 2019
- Columns: Channel Grouping, Country, Date, Device Category,
  Page Title, Source Medium, Bounces, Exits, Page Load Time,
  Pageviews, Sessions, Time on Page, Unique Pageviews

## Key Metrics
| Metric | Value |
|---|---|
| Total Sessions | 418,062 |
| Total Exits | 139,310 |
| Total Bounces | 90,216 |
| Avg Time on Page | 98.49 sec |
| Total Unique Pageviews | 624,704 |
| Avg Page Load Time | 71.61 sec |

## Features
- KPI cards for all core metrics
- Monthly sessions trend (2017–2019)
- Sessions vs Bounces line chart over time
- Device category breakdown (Desktop/Mobile/Tablet)
- Top 5 pages by unique pageviews
- Top 5 countries by unique pageviews
- Channel Grouping slicer for interactive filtering
- Custom coral/pink theme

## Tools & Skills Used
- Power BI Desktop
- DAX (10+ custom measures)
- Power Query (data cleaning, type transformation)
- Data modelling (DateTable, relationships)

## DAX Measures
```dax
Total Sessions = SUM(WebData[Sessions])
Total Bounces = SUM(WebData[Bounces])
Bounce Rate % = DIVIDE(SUM(WebData[Bounces]),
                SUM(WebData[Sessions]), 0) * 100
Avg Time on Page = AVERAGE(WebData[Time on Page])
```

## How to Use
1. Download the `.pbix` file
2. Open in Power BI Desktop
3. Update the data source path to your local CSV file
4. Refresh data — all visuals update automatically
5. Use the Channel Grouping slicer to filter by traffic source
