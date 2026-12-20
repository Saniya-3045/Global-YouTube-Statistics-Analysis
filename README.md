# Global YouTube Statistics Analysis – Power BI

## Project Overview
This project analyzes global YouTube channel statistics using Microsoft Power BI. It explores channel performance, subscriber distribution, video views, uploads, channel rankings, and category-wise trends through interactive visualizations.

## Tools & Technologies
- Microsoft Power BI
- Power Query
- DAX
- Data Visualization
- Power BI Service

## Dataset
The dataset contains information about global YouTube channels, including:
- Channel Name
- Subscribers
- Video Views
- Category
- Country
- Channel Type
- Uploads
- Video Views Rank
- Channel Type Rank
- Subscribers for Last 30 Days

## Data Preparation
- Examined dataset columns and data types.
- Handled data quality issues and missing values.
- Removed unnecessary geographical columns where they were not required for the analysis.
- Prepared data for visualization and analysis using Power Query.

## Key Performance Indicators (KPIs)
- Maximum Uploads
- Minimum View Rank
- Average Views Last 30 Days
- Total Uploads

## DAX Calculations

### Measures

**Maximum Uploads**
```dax
Maximum Uploads =
MAX('Global YouTube Statistics'[uploads])
```

**Minimum View Rank**
```dax
Minimum View Rank =
MIN('Global YouTube Statistics'[video_views_rank])
```

### Calculated Column

**Viewed by Subscriber**
```dax
Viewed by Subscriber =
DIVIDE(
    'Global YouTube Statistics'[video views],
    'Global YouTube Statistics'[subscribers]
)
```

## Visualizations

1. KPI Cards – Displaying key performance indicators.
2. Line Chart – Maximum uploads by channel title.
3. Decomposition Tree – Rank-wise category analysis.
4. Treemap – Sum of subscribers by category.
5. Radar Chart – Average channel type rank by channel type.
6. Table Visual – Channel type and viewed-by-subscriber analysis.

## Dashboard Features
- Category-wise subscriber analysis.
- Channel upload comparisons.
- Channel ranking analysis.
- Subscriber and view performance analysis.
- Interactive report exploration.

## Power BI Service
The completed Power BI report was published to Power BI Service for online access and report sharing.

## Project Structure
- Dataset – Original dataset.
- Dashboard – Power BI report (.pbix).
- Images – Dashboard screenshots.
- README.md – Project documentation.

## Project Objective
To explore global YouTube channel performance and identify meaningful patterns in subscriber distribution, video views, uploads, and channel rankings using Power BI.

## Author
Data Analytics Portfolio Project