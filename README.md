# Flipkart Product Analytics Dashboard

An interactive **Power BI dashboard** built to explore Flipkart product, sales, discount, rating, seller, return-policy, and inventory data. The report is organized into four pages so users can move from a high-level landing page to focused product and seller analysis.

> **Project file:** `Sales Performance Analytics Dashboard.pbix`  
> **Tool:** Microsoft Power BI Desktop  
> **Data model shown in the report:** Flipkart product data and derived analytical tables

---

## Dashboard Preview

### 1. Home
The landing page introduces the Flipkart Product Analytics Dashboard and provides a simple entry point to the report.

![Dashboard Home](assets/home.webp)

### 2. Sales Insights
Highlights product and sales performance through KPI cards, category distribution, top-selling products, and popular buyer sub-categories. Available slicers include main category and sub-category.

![Sales Insights](assets/sales-insights.webp)

### 3. Discounts & Ratings
Summarizes average discount and average rating, lists top-rated products, and compares average discount across main product categories. The main-category slicer supports focused analysis.

![Discounts and Ratings](assets/discounts-ratings.webp)

### 4. Inventory & Sellers
Explores seller-level product counts, return-policy distribution, and low-stock products. Seller and return-policy slicers allow users to narrow the view.

![Inventory and Sellers](assets/inventory-sellers.webp)

---

## Key Features

- **Sales overview:** total products, total units sold, average price, category mix, top-selling products, and popular sub-categories.
- **Discount analysis:** average discount overall and by main category.
- **Product ratings:** average rating and a table of highly rated products.
- **Seller analysis:** product counts by seller and total seller count.
- **Return-policy analysis:** distribution of products by return-policy status.
- **Inventory monitoring:** low-stock product view.
- **Interactive exploration:** slicers for categories, sub-categories, sellers, and return-policy status, where available on the relevant report pages.

## Report Structure

| Page | Purpose | Main visuals / metrics |
|---|---|---|
| Home | Project landing page | Dashboard title and navigation |
| Sales Insights | Understand product and sales performance | KPI cards, category donut chart, top-selling products, popular sub-categories |
| Discounts & Ratings | Compare discounts and product ratings | Average discount, average rating, top-rated products, discount by category |
| Inventory & Sellers | Review sellers, returns, and stock | Sellers with most products, total sellers, return-policy distribution, low-stock products |

## Data Model / Tables

The Fields pane in the supplied Power BI report shows these analytical tables:

- `flipkart_products`
- `category_total_sales`
- `category_avg_discount`
- `popular_subcategories`
- `top_selling_products`
- `top_rated_products`
- `sellers_with_most_products`
- `return_policy_distribution`
- `low_stock_products`

These names are taken from the report's visible Fields pane. The exact source-file schema, refresh process, and transformation steps are not documented in the screenshots, so they are not assumed here.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query / Power BI data model
- Power BI visualizations, KPI cards, tables, and slicers

## How to Open

1. Download or clone this repository.
2. Open `Sales Performance Analytics Dashboard.pbix` using **Power BI Desktop**.
3. If Power BI prompts for data-source access or credentials, follow the prompt and update the source path if required.
4. Select **Refresh** if the original data source is available.
5. Use the page tabs and slicers to explore the report.

> The PBIX file is the interactive report. The screenshots in `assets/` are static previews for visitors who do not have Power BI Desktop.

## Repository Structure

```text
.
├── README.md
├── Sales Performance Analytics Dashboard.pbix
└── assets/
    ├── home.webp
    ├── sales-insights.webp
    ├── discounts-ratings.webp
    └── inventory-sellers.webp
```

## Notes

- The dashboard screenshots show the report as captured in Power BI Desktop.
- Metrics and rankings are based on the data loaded into the PBIX at the time of capture.
- This repository documents the visible report features; it does not claim a live connection, automated refresh, or a specific business impact.

---

## Author

**Your Name**  
Add your GitHub profile or LinkedIn URL here.
