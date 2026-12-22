# Global Superstore Sales Analysis

A Power BI sales-analysis project built from the Global Superstore dataset. The report provides an interactive view of sales, profit, order value, quantity, customers, products, geographic distribution, and sales trends from 2011 through 2014.

## Dashboard Preview

![Global Superstore Sales Analysis dashboard](Screenshots/Screenshot%202026-11-07%20112003.png)

The dashboard combines summary KPIs with category, geography, customer, product, and time-based views. It uses a restrained neutral palette and a left-side filter panel for Segment, Ship Mode, and Category.

## Key Metrics

The sample dashboard view reports:

| Metric | Dashboard value |
|---|---:|
| Total Sales | 12.64M |
| Total Profit | 1.47M |
| Average Order Value | $505.01 |
| Average Quantity | 3.48 |

Additional source coverage includes:

- 51,290 dataset records
- 147 countries
- 13 regions
- 2011-2014 order years
- 3 categories: Furniture, Office Supplies, and Technology
- 3 customer segments: Consumer, Corporate, and Home Office

## Dashboard Features

- **Segment filter:** Consumer, Corporate, and Home Office
- **Ship Mode filter:** First Class, Same Day, Second Class, and Standard Class
- **Category filter:** Furniture, Office Supplies, and Technology
- **Sales by Category:** Donut chart comparing category contribution
- **Sales Trend by Order Date:** Area chart showing sales growth across the report period
- **Sales Distribution by Country:** Interactive world map
- **Top 5 Customers by Sales:** Customer ranking for sales performance
- **Sales Trend by Ship Date:** Shipping-date trend using a Year/Month toggle
- **Top 10 Products by Sales:** Horizontal product ranking
- **KPI cards:** Sales, profit, average order value, and average quantity

## Dataset

The source file is located at:

- [Global Superstore Dataset/superstore.csv](Global%20Superstore%20Dataset/superstore.csv)

The CSV contains order, customer, product, geography, shipment, and performance fields. The report uses core fields such as:

| Field | Description |
|---|---|
| Order.ID | Unique identifier for an order |
| Order.Date | Date when the order was placed |
| Ship.Date | Date when the order was shipped |
| Customer.ID | Unique customer identifier |
| Customer.Name | Customer name |
| Segment | Consumer, Corporate, or Home Office |
| Category | Furniture, Office Supplies, or Technology |
| Sub.Category | More detailed product category |
| Product.ID | Unique product identifier |
| Product.Name | Product name |
| Sales | Sales amount for the order line |
| Profit | Profit for the order line |
| Quantity | Number of units sold |
| Discount | Discount applied to the order line |
| Country | Customer country |
| State | Customer state or province |
| City | Customer city |
| Region | Sales region |
| Market | Market or trade group |
| Market2 | Detailed market grouping |
| Ship.Mode | Delivery service level |
| Shipping.Cost | Cost associated with shipment |
| Order.Priority | Critical, High, Medium, or Low priority |
| Year | Calendar year derived from the order date |
| weeknum | Week number derived from the order date |
| Row.ID | Dataset row identifier |

`Sales`, `Profit`, `Quantity`, `Discount`, and `Shipping.Cost` are the principal quantitative fields. `Order.Date` and `Ship.Date` support time intelligence and trend analysis.

## Project Files

```text
global-sales-analysis/
├── Global Analysis Dashboard.pbix
├── Global Superstore Dataset/
│   └── superstore.csv
├── Screenshots/
│   └── Screenshot 2026-11-07 112003.png
└── README.md
```

- **Global Analysis Dashboard.pbix:** Power BI Desktop report and dashboard.
- **superstore.csv:** Source data used by the report.
- **Screenshots:** Exported dashboard preview images.

## Getting Started

### Prerequisites

- Microsoft Power BI Desktop
- Local access to the source CSV

### Open the Dashboard

1. Clone or download this repository.
2. Open `Global Analysis Dashboard.pbix` in Power BI Desktop.
3. If prompted, update the CSV source path to point to `Global Superstore Dataset/superstore.csv`.
4. Select **Refresh** to load the data.
5. Use the left-side filters to explore segments, shipping modes, and categories.

## Refreshing the Data

1. In Power BI Desktop, open **Transform data** if a column or value transformation needs adjustment.
2. Verify that the source step points to the repository CSV.
3. Select **Close & Apply**.
4. Select **Refresh** on the Home ribbon.

When replacing the CSV, preserve the existing column names and data types unless the report model is also updated.

## Recreating the Analysis

A practical workflow for recreating the report is:

1. Import `superstore.csv` into Power BI Desktop.
2. Create or confirm date relationships and a calendar table if using advanced time intelligence.
3. Set numeric fields such as `Sales`, `Profit`, `Quantity`, and `Discount` to the correct types.
4. Create measures for:
   - Total Sales
   - Total Profit
   - Average Order Value
   - Average Quantity
5. Build the KPI cards and visualizations shown in the dashboard preview.
6. Add report-level or visual-level filters for `Segment`, `Ship.Mode`, and `Category`.
7. Format visuals consistently and export a dashboard screenshot.

## Example Measures

The following DAX patterns represent the main KPIs:

```DAX
Total Sales = SUM(superstore[Sales])

Total Profit = SUM(superstore[Profit])

Average Order Value =
    DIVIDE([Total Sales], DISTINCTCOUNT(superstore[Order.ID]))

Average Quantity = AVERAGE(superstore[Quantity])
```

Measure names or the source table name may differ in the existing `.pbix` model.

## Analysis Ideas

- Compare profitability by category, market, region, and shipping mode
- Identify products or regions that generate sales but low or negative profit
- Analyze discount levels against profit margins
- Compare order trends by year and quarter
- Evaluate whether faster shipping modes correspond to higher sales or profit
- Identify repeat customers and high-value customer segments
- Examine seasonal patterns using `Order.Date` and `weeknum`

## Data and Interpretation Notes

- The CSV is a 51,290-row analytical extract and may contain one record per order line rather than one record per order.
- Totals should be interpreted by grain. Adding `Sales`, `Profit`, or `Quantity` at the order-line level is more appropriate than counting the number of rows as unique orders.
- `Average Order Value` should divide sales by unique `Order.ID`, not by the total row count.
- Check date fields and data types in Power Query before creating time-based calculations.
- Dashboard values are a snapshot of the report build and may differ after source refresh or filter changes.

## Suggested Tools

- Microsoft Power BI Desktop for report development
- Power Query for data cleaning and transformation
- DAX for measures and calculations
- CSV-compatible tools for source validation

## License

No license is currently specified for this project. All rights and usage permissions for the source dataset or report should be confirmed before redistribution or commercial use.
