# Sales Dashboard (Sales_Dashboard.xlsx)

## Overview

This is a self-contained, **pure-Excel interactive sales dashboard** built on the classic
"Superstore" retail dataset. It has no external data connections, macros, or add-ins —
everything runs on native Excel features: PivotTables, PivotCharts, and Slicers, all wired
back to a single raw-data table.

- **Rows of raw data:** ~9,994 orders (2014–2017)
- **Sheets:** 8
- **PivotTables:** 6
- **Charts (PivotCharts):** 4 classic charts (line, area, pie, bar) + 1 funnel chart + 1 filled (region) map
- **Slicers:** Year and Category
- **Data connections / macros:** None — fully static/offline workbook

## File Structure

| Sheet | Purpose |
|---|---|
| `superstore` | Raw transactional data (source table for every PivotTable) |
| `Monthly Sales` | PivotTable — Sales summed by Month |
| `Top 5 Customers` | PivotTable — Sales/Profit ranked by Customer Name (full customer list, top 5 surfaced) |
| `Sales By state` | PivotTable — Sales summed by State |
| `Customer Count` | PivotTable — Count of distinct customers by Category |
| `Profit gain over time` | PivotTable — Profit by Year, broken out by Category (row/column crosstab) |
| `Sales by category` | PivotTable — Sales by Category / Sub-Category |
| `DASHBOARD` | Visual canvas: 6 charts + 2 slicers, no cell data of its own |

## Raw Data (`superstore` sheet)

Columns: `Order Date`, `Year`, `Month`, `Customer Name`, `State`, `Category`, `Sub-Category`,
`Product Name`, `Sales`, `Quantity`, `Profit`.

This is the single source table. Every PivotTable in the workbook pulls from this range (or
from a shared PivotCache built on it), so refreshing here and hitting **Refresh All**
(Data ▸ Refresh All, or right-click any PivotTable ▸ Refresh) updates every chart and table
downstream.

## Dashboard Canvas (`DASHBOARD`)

This sheet holds no data of its own — it's a pure visual layout referencing the PivotTables
above. It contains:

**Charts (6 total):**
1. **Line chart** — trend over time (likely Sales/Profit by month or year)
2. **Area chart** — cumulative/stacked view over time
3. **Pie chart** — category or sub-category share of sales
4. **Bar chart** — ranked comparison (e.g., top customers or states)
5. **Funnel chart** — drop-off / ranked-stage visualization (modern Excel chart type)
6. **Filled Map chart** — Sales or Profit by U.S. state, shown geographically

**Slicers (2):**
- **Year** — filters all connected PivotTables/charts to a selected year
- **Category** — filters all connected PivotTables/charts to Furniture / Office Supplies / Technology

Because the slicers are connected to multiple PivotTables at once, clicking a Year or Category
button updates every chart on the dashboard simultaneously.

## How to Use

1. Open the workbook in Excel (not fully supported for interactivity in Google Sheets/LibreOffice —
   slicers and filled-map charts are Excel-specific features).
2. Use the **Year** and **Category** slicers on the `DASHBOARD` tab to filter the whole view.
3. To add new orders: append rows to the bottom of the `superstore` table, then
   **Data ▸ Refresh All** to push the new data into every PivotTable and chart.

## Notes

- No VBA/macros are present — it's a plain `.xlsx`, not `.xlsm`.
- No external or file-based links — all PivotCaches read from the `superstore` sheet inside this file.
- The Filled Map charts require Excel's built-in geographic data service; they may not render
  in older Excel versions or in non-Excel spreadsheet apps.
