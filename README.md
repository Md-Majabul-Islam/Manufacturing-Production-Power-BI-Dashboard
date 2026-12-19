# Manufacturing Production Power BI Dashboard

A 3-page Power BI report that tracks output, OEE (Overall Equipment Effectiveness), downtime and quality across 3 plants, 8 production lines and 32 machines, from January 2025 to November 2026.

Developed by **Majabul Islam**.

## Report pages

### 1. Executive Overview
![Executive Overview](Screenshots/01_Executive_Overview.png)

### 2. OEE Analysis
![OEE Analysis](Screenshots/02_OEE_Analysis.png)

### 3. Downtime and Quality
![Downtime and Quality](Screenshots/03_Downtime_and_Quality.png)

## Features
- Year, Plant and Shift slicers, synced across all pages
- A Reset Filters button that clears all slicers
- Page navigation buttons
- Bookmark toggles: By Category / By Product on page 1, Chart View / Table View on page 2
- Visuals include KPI cards, a combo chart, a gauge, an area chart, a donut, a treemap, a scatter chart, stacked columns, a matrix and tables

## Key numbers
| KPI | Value |
|---|---|
| OEE | 76.1% |
| Availability / Performance / Quality | 91.5% / 86.4% / 96.2% |
| Total Produced | 31.7M units |
| Revenue | $41.6M |
| Downtime | 10,130 hours across 16,288 events (MTTR 42.6 min) |

## Data model
A star schema with 3 fact tables (`FactProduction`, `FactDowntime`, `FactQuality`) and 9 dimension tables (Date, Plant, Line, Machine, Product, Shift, Operator, Defect Type, Downtime Reason). The CSV files are in `data_source/`. The dataset is synthetic sample data.

Key DAX measures:
```DAX
Availability = DIVIDE(SUM(FactProduction[RunTimeMin]), SUM(FactProduction[PlannedTimeMin]))
Performance  = DIVIDE(SUMX(FactProduction, FactProduction[ProducedQty] * FactProduction[IdealCycleTimeSec] / 60), SUM(FactProduction[RunTimeMin]))
Quality      = DIVIDE([Good Qty], [Total Produced])
OEE          = [Availability] * [Performance] * [Quality]
```

## How to open
1. Clone or download this repository.
2. Open `Power BI Report/Manufacturing Production Power BI Report.pbip` in Power BI Desktop. The report uses the Power BI Project (PBIP) format.
3. Under **Transform data → Edit parameters**, set `DataFolder` to the full path of your `data_source` folder.
4. Click **Refresh**.
