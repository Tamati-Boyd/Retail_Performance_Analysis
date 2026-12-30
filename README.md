# Retail Performance Analysis

An Excel-based analysis of 4 years of sales (2022-2025) from a fictional department store chain with 25 stores distributed across the United States. It uses Power Query and a Power Pivot data model. DAX measures and PivotTables handle analysis while PivotCharts are used for dashboard visualizations. The goal is to find out what drove profit growth, which regions and stores are efficient, and where to focus next.

![Dashboard](images/dashboard.png) [Dashboard Images](docs/images/README.md)

> **Data note:** The dataset is AI-generated and represents a fictional company. The findings describe this data, not a real business.

## Headline findings

Sales grew about 15% from 2022 to 2025 ($368.7M to $423.9M), but net margin rose from 1.4% to 6.9%. Most of that jump was **operating leverage, not margin improvement**:

- Operating expense is a fixed annual amount per store ($101.5M in total, identical every year), so almost every added dollar of gross profit reached the bottom line.
- Of the $24.2M gain in gross profit, about two-thirds came from selling more at the 2022 margin, and about one-third came from the 1.9-point gross margin improvement (28.95% to 30.88%).
- Of the 5.5-point net margin gain, 3.6 points came from the falling operating expense ratio (27.5% to 24.0% of sales) and 1.9 points from gross margin.

## Other findings

- **Regions:** Every region improved every year, and the ranking never changed: West, South, Northeast, Midwest. Gross margin is nearly identical across regions (0.14-point spread), so the gap comes from how much each region sells against its fixed costs. The Midwest went from a loss (−0.8%) to 5.2%.
- **Products:** Gross margin rose every year in all five categories and all 30 products. High margin does not mean high profit: Paper Clips earn a 58.3% margin but only $2.0M gross profit, while Laptops earn 21.7% and generate $15.1M.
- **Stores:** Loss-making stores fell from 11 of 25 in 2022 to 1 in 2025. Store size is the dividing line: the 10 Superstores earn a 10.0% net margin versus 4.1% for the 15 Standard stores. Buffalo and Milwaukee remain the main underperformers, both near break-even in 2025.

## Recommendations (summary)

1. Prioritize sales growth on the existing store base, after testing the fixed-cost assumption.
2. Investigate the persistent underperformers (Buffalo, Milwaukee).
3. Study what changed at Hartford, Richmond, and St. Louis, which have turned profitable.
4. Treat margin as a secondary lever to monitor.

## Tools

Excel 2021 · Power Query · Power Pivot (Data Model) · DAX · PivotTables and PivotCharts

## Data

Four CSV files:

| Table | Role | Rows |
|---|---|---|
| `sales.csv` | Fact table: units, sales amount, COGS, gross profit | 450,000 |
| `stores.csv` | Dimension: region, state, city, store type, square feet, annual operating expense | 25 |
| `products.csv` | Dimension: category, sub-category | 30 |
| `date.csv` | Date dimension | 1,461 |

Coverage: 2022–2025, 22 states, 4 regions.

## Approach

**Data preparation.** Power Query loads the four tables into the Data Model. The 450,000-row fact table is never loaded to a worksheet.

**Model.** A star schema: the sales fact table joins to the stores, products, and date dimensions. 

**Measures.** Core measures (Total Sales, Total Gross Profit, Gross Margin, Operating Expense, Opex % of Sales, Net Profit, Net Margin) are in a *Core Measures* table. Growth rates, a selected-years label, and sales per square foot are in a *Misc Measures* table.

**Analytical challenge.** Operating expense is recorded per store per year. A simple `Net Profit` that subtracts one year of operating expense from several years of gross profit overstates multi-year results. This measure charges each selected year's expense separately:

```dax
Operating Expense :=
SUMX (
    FILTER ( VALUES ( 'date'[Year] ), [Total Sales] > 0 ),
    SUM ( stores[Annual OpEx] )
)

Net Profit := [Gross Profit] - [Operating Expense]

Opex % of Sales := DIVIDE ( [Operating Expense], [Total Sales] )
```

The all-years Net Profit ($67.9M) equals the sum of the four individual years.

## Data validation

- No nulls, duplicate records, orphaned store or product keys, or dates outside the date table.
- Gross profit equals sales minus COGS on every row.
- 27 of the 450,000 transactions have negative gross profit (about $4,500 in total). They were left in.
- The Products table's MSRP and landed cost do not reconcile with realized prices in the Sales table, so all dollar analysis uses the Sales table's Sales Amount and COGS.
- Every figure in the case study was independently recomputed from the source CSVs.

## Limitations

- The data is synthetic, and operating expense is a fixed annual value per store. In a real business, growth often requires added labor or marketing, so the fixed-cost conclusion should be tested before acting on it.
- The dataset has no labor, inventory, promotion, or customer traffic data, so it can show where performance differs but not why.

## Repository contents

```
├── README.md
├── docs/Retail Performance Analysis.xlsx              # workbook with data model, measures, dashboard
├── docs/RetailPerformance_CaseStudy.pdf               # full write-up
├── docs/data/                                         # sales.csv, stores.csv, products.csv, date.csv
└── docs/images/                                       # dashboard and data model images
                                                       
```
** NOTE: Due to github's file size limit, sales.csv is compressed (sales.zip) **

## Using the workbook

The Data Model is embedded in the workbook, so it opens without the CSVs. Use the CSVs in `data/` only if you want to refresh the queries (Data → Refresh All, after pointing the Power Query sources at your local folder). The dashboard has a year slicer for comparing individual years or ranges.

## Author

**Tom Boyd** · [Portfolio](#) · [LinkedIn](#)
