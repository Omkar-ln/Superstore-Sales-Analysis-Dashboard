# Superstore Sales Analysis Dashboard

An interactive **Power BI dashboard** and **Excel analysis** of the Superstore retail dataset (January 2014 to December 2017). The project shows how sales and profit change over time and across regions, categories, products, customers and states, and points out where the business loses money.

**Tools:** Power BI Desktop, DAX, Excel
**Dataset:** Superstore sample retail dataset (publicly available), 9,994 order lines, 793 customers, 1,850 products, 49 states

---

## Dashboard preview

| Executive Overview | Product Performance |
|---|---|
| ![Executive Overview](/images/page1_executive_overview.png) | ![Product Performance](/images/page2_product_performance.png) |

| Customer & Segment | Product Details |
|---|---|
| ![Customer & Segment](/images/page3_customer_segment.png) | ![Product Details](/images/page4_product_details.png) |

---

## What is in this repository

| File | Description |
|---|---|
| [Superstore Sales Dashboard.pbix](Superstore%20Sales%20Dashboard.pbix) | The Power BI dashboard (4 pages) |
| [Superstore Sales Insights Excel File.xlsx](Superstore%20Sales%20Insights%20Excel%20File.xlsx) | Source data and Excel analysis |
| [Insights.xlsx](Insights.xlsx) | Insights found during the analysis |
| `images/` | Dashboard screenshots |
| README.md | Project overview |

---

## Business questions

- How have sales, profit and margin changed from 2014 to 2017?
- Which months and quarters are the strongest?
- Which regions, categories, sub-categories and products make or lose money?
- Who are the biggest customers, and which segment is the largest?
- Which state and ship mode are used the most?

---

## Approach

1. **Loaded and cleaned** the Superstore data from Excel into Power BI.
2. **Built a Date table** with DAX `CALENDAR`, marked it as the date table and related it to `Order Date`.
3. **Wrote DAX measures** for sales, profit, margin, orders, customers, units and year-over-year comparisons.
4. **Designed four report pages** with a consistent green theme, a navigation menu and slicers for Year, Region and Category.
5. **Analysed the data** by year, month, quarter, region, category, product, customer, state and ship mode, and recorded the findings.
6. **Checked the results** against the source data in Excel.

---

## Dashboard pages

**1. Executive Overview**
- KPI cards: Total Sales, Total Profit, Profit Margin %, Total Orders
- Monthly sales trend by year (area chart)
- Sales by region (bar) and by category (donut)
- Profit by region and category (matrix)

**2. Product Performance**
- Sales by sub-category
- Profit margin % by sub-category
- Top 10 and bottom 10 products by sales

**3. Customer & Segment**
- Sales by segment (donut), and sales vs profit by segment
- Top 10 customers (sales, profit, orders)
- Top states by sales (bar and treemap)

**4. Product Details**
- KPI cards: Sales, Profit, Margin %, Units Sold, Products
- Loss-making sub-categories (sales, profit, margin, average discount)
- Monthly sales line chart and sales by ship mode

**Interactivity:** slicers for **Year, Region and Category**, a page-navigation menu, and a consistent green theme.

---

## Key insights

**Overall**
- Total sales are **$2.30M** and total profit **$286K**, a margin of **12.47%**, from 5,009 orders and 793 customers.
- The average order value is **$458.61**.

**Yearly trend**
- 2014 sales were $484K. In 2015 sales fell 2.8% to $471K, but profit rose from $50K to $62K and margin rose by about 3 points (10.2% to 13.1%).
- 2016 had the fastest growth: sales $609K (+29.5%), profit $82K, margin 13.43%.
- 2017 sales were $733K (+20.4%) and profit $93K, but margin fell to 12.74%.

**Seasonality**
- February has the lowest sales and November the highest. The monthly pattern is almost the same every year.
- Q4 is the most profitable quarter ($110.6K) and also has the highest sales.

**Region and category**
- West has the highest sales ($725K), profit ($108K) and margin (14.9%). Central has the lowest margin (7.9%).
- Furniture loses money only in the Central region (-$2.9K).
- Technology has the highest sales ($836K) and the highest profit ($145K).

**Sub-categories and products**
- Labels has the highest margin (44.4%); Tables has the lowest (-8.6%).
- **Tables (-$17.7K), Bookcases (-$3.5K) and Supplies (-$1.2K) are loss-making.** Tables and Bookcases have good sales but lose money.
- Chairs, Machines and Tables sell well but earn little or lose money.
- 301 of 1,850 products lose money, a total of $77.1K.

**Customers and location**
- Consumer is the largest segment (50.56% of sales, $1,161,401), then Corporate (30.74%, $706,146) and Home Office (18.7%, $429,653).
- The top 10 customers make $153,811 in sales (6.7% of the total).
- Sean Miller is a top customer ($25,043 in sales) but has a net loss of $1,981.
- California has the highest sales ($458K) and profit ($76.4K).

**Shipping**
- Standard Class is the most used ship mode (59% of sales) and earns the most total profit, but its margin per sale is the lowest (12.1%).

---

## Recommendation

- Review pricing and costs for **Tables, Bookcases and Supplies**, the three loss-making sub-categories.

---

## DAX measures

| Measure | Purpose |
|---|---|
| `TOTAL SALES`, `TOTAL PROFIT` | Sum of sales and profit |
| `PROFIT MARGIN %` | Profit divided by sales |
| `TOTAL ORDERS`, `TOTAL CUSTOMERS`, `UNIT SOLD`, `PRODUCTS` | Counts |
| `AVERAGE DISCOUNT` | Average discount per order line |
| `SALES YOY %`, `PROFIT PY`, `PROFIT MARGIN PY` | Year-over-year comparisons |

```dax
TOTAL SALES = SUM(Superstore_Dataset[Sales])
PROFIT MARGIN % = DIVIDE([TOTAL PROFIT], [TOTAL SALES])
SALES YOY % = DIVIDE([TOTAL SALES] - [SALES PY], [SALES PY])
```

---

## Skills demonstrated

Power BI dashboard design, DAX, data modelling (Date table and relationships), data cleaning, Excel analysis, data visualization, business insight writing.

---

## Next steps

- Add a discount analysis chart (margin by discount band).
- Add report-page tooltips.
- Add a drill-through page from product to its detail.

---

## How to open the dashboard

1. Download `Superstore Sales Dashboard.pbix` from this repository.
2. Open it in **Power BI Desktop** (free from Microsoft).
3. Use the slicers (Year, Region, Category) and the menu on the left to explore the four pages.

---

## Author

**Omkar Ashok Jelugadekar**
[GitHub](https://github.com/Omkar-ln) | [LinkedIn](https://www.linkedin.com/in/omkarjelugadekar/)
