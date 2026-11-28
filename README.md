# Supermart Grocery Sales Dashboard

**Student:** Ayan Mukherjee | **Tool used:** Microsoft Excel

## 1. Project overview
Management at Sapphire IQ wants an interactive Excel dashboard to monitor sales, profit, product categories and sub-categories, discount behavior, and geographic performance in one place. The report helps leadership answer key business questions quickly without sorting through raw transaction rows.

## 2. Dataset
- **Size:** 9,994 records and 11 columns (`Supermart Grocery Sales - Retail Analytics Dataset (1).csv`).
- **Date range:** `Order Date` spans from `2015-01-03` to `2018-12-30`.
- **Brief coverage:** Covers overall sales and profit performance (totals, category share, time trend, and regional sales), product and sub-category performance (including high sales versus lower profit), profit and discount relationships, and geographic performance across states and cities.

## 3. Data preparation
- **Checks done:** Verified 9,994 rows and 11 columns with zero missing/null values; checked numeric fields (`Sales`, `Discount`, `Profit`); handled mixed date formats in `Order Date` (`MM/DD/YYYY` slash dates and `DD-MM-YYYY` dash dates) in Power Query/helper columns so all dates parsed into true Excel dates formatted as `dd-mm-yyyy` while keeping the original CSV untouched in `data/`.
- **Fields I created:** Cleaned date field (`Clean_Date` / `dd-mm-yyyy`), `Year` (`=YEAR(...)`), `Profit Margin %` (`=IFERROR(Profit/Sales, 0)`), and optional discount tiers (`Low 10%-15%`, `Medium 16%-25%`, `High 26%-35%`) for chart readability.
- **How I treated cancelled and returned orders:** This dataset does not include order status, return, or cancellation columns, so no rows were excluded as cancelled or returned orders.

## 4. KPI definitions
- `Total Sales = SUM('Supermart_Data'[Sales])` (or PivotTable `Sum of Sales` = **14,956,982**)
- `Total Profit = SUM('Supermart_Data'[Profit])` (or PivotTable `Sum of Profit` = **3,747,121.20**)
- `Profit Margin % = Total Profit / Total Sales` (overall = **25.05%**)
- `Average Discount % = AVERAGE('Supermart_Data'[Discount])` (overall = **22.68%**, ranging from `10%` to `35%`)

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. **Steady multi-year growth:** Total sales reached **14,956,982** and total profit reached **3,747,121.20** (**25.05%** overall margin), growing every year from **2,975,599** in 2015 to **3,131,959** in 2016, **3,871,912** in 2017, and **4,977,512** in 2018.
2. **Category and sub-category leaders vs. margin trade-offs:** **Eggs, Meat & Fish** leads category sales at **2,267,401** (**15.16%** share, **25.02%** margin), while **Snacks** leads profit at **568,178.85** (**2,237,546** sales, **25.39%** margin). At the sub-category level, **Health Drinks** (**1,051,439** sales) and **Soft Drinks** (**1,033,874** sales) top revenue, whereas **Oil & Masala** (**24.43%** category margin) and sub-categories such as **Spices** (**23.82%** margin on **672,876** sales), **Chicken** (**23.83%** margin on **520,497** sales), and **Atta & Flour** (**23.91%** margin on **534,649** sales) operate at lower margins than **Noodles** (**26.34%**) and **Fish** (**26.27%**).
3. **Discounts and profit:** Discount rates span `10%` to `35%` (average **22.68%**) with near-zero linear correlation (`r = 0.00`) between discount and profit; profit margins stay close to **25%** across Low (**25.05%**), Medium (**24.85%**), and High (**25.26%**) discount brackets.
4. **Regional and city concentration:** **West** leads regional sales at **4,798,743** (**32.08%** share, **1,192,004.61** profit), followed by **East** (**4,248,368**, **28.40%** share), **Central** (**3,468,156**, **23.19%** share), and **South** (**2,440,461**, **16.32%** share), while `North` has only 1 order (**1,254**). All records are in **Tamil Nadu** across 24 cities, with **Kanyakumari** (**706,764** sales, **24.37%** margin), **Tenkasi** (**643,652** sales, **24.27%** margin), and **Namakkal** (**598,530** sales, **24.31%** margin) posting higher sales volume alongside lower margins than **Karur** (**26.36%**) and **Bodi** (**26.03%**).

## 7. Recommendations
1. **Review pricing and cost structure on lower-margin staple/spice lines:** Audit procurement and promotional pricing on **Oil & Masala** (**24.43%** margin), **Spices** (**23.82%**), **Chicken** (**23.83%**), and **Atta & Flour** (**23.91%**) to lift margins closer to high-margin lines like **Noodles** (**26.34%**) and **Fish** (**26.27%**).
2. **Optimize assortment and margin focus in high-volume cities:** In high-sales cities with below-median margins—such as **Kanyakumari** (**706,764** sales, **24.37%** margin) and **Tenkasi** (**643,652** sales, **24.27%** margin)—bundle higher-margin items and review local cost/discount execution rather than relying purely on volume.
3. **Maintain disciplined discount rules rather than broad discounting:** Because higher discount tiers do not automatically increase profit margins in this dataset, keep discounts targeted and tied to inventory or basket-building goals rather than blanket markdowns.

## 8. How to use the dashboard
Use the slicers (such as `Region`, `Category`, `City`, and `Year`) on the dashboard sheet to filter KPIs and charts dynamically; select any slicer item or clear filters using the top-right slicer clear button to return to the full view.

## 9. Limitations
- All records in the dataset are from **Tamil Nadu**, and `North` has only 1 order, limiting broad multi-state or north-region comparisons.
- Order status, returns, cancellations, unit cost, and customer demographics are not included in the CSV, so net-after-return revenue and true unit cost drivers cannot be evaluated.
