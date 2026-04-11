# Global Sales Performance Dashboard (Power BI)
## Overview

This project presents a comprehensive Global Sales Analysis Dashboard built using Power BI. The dashboard provides insights into sales performance, profitability, regional trends, product categories, and return impact using a retail dataset.

The objective of this project is to enable data-driven decision-making by identifying key business trends, inefficiencies, and growth opportunities.

Business Problem

A global retail company wants to:

Analyze overall sales and profit performance
Identify high-performing regions and markets
Understand product category contributions
Monitor return trends and their impact on profit
Optimize operations and improve profitability

## Data Understanding & Structure

This project is based on a retail dataset that simulates operations of a **global e-commerce company**. The data is structured to capture sales transactions, returns, and regional management details.

### Data Model Overview

The dataset follows a **relational structure** with three main tables:

* **Orders (Fact Table)** → Core transactional data
* **Returns (Supporting Table)** → Tracks returned orders
* **People (Dimension Table)** → Maps regions to managers

Relationships:

* Orders ↔ Returns → Connected via **Order ID**
* Orders ↔ People → Connected via **Region**

This structure enables efficient filtering, aggregation, and cross-analysis in Power BI.

### Orders Table (Fact Table)

This is the primary table containing detailed sales transactions.

**Key Columns:**

* `Order ID` – Unique identifier for each order
* `Order Date` – Date of purchase
* `Ship Date` – Date of shipment
* `Ship Mode` – Delivery method (Standard, Express, etc.)
* `Customer ID / Name` – Customer details
* `Segment` – Customer type (Consumer, Corporate, Home Office)
* `Country, City, State, Region, Market` – Geographic information
* `Product ID, Category, Sub-Category, Product Name` – Product hierarchy
* `Sales` – Revenue generated
* `Quantity` – Units sold
* `Discount` – Discount applied
* `Profit` – Profit earned per transaction

### Returns Table

Tracks which orders were returned.

**Key Columns:**

* `Order ID` – Links to Orders table
* `Returned` – Yes/No flag

**Purpose:**

* Enables analysis of return rates
* Helps evaluate impact on profit


### People Table

Maps regions to responsible managers.

**Key Columns:**

* `Region`
* `Person (Manager Name)`

**Purpose:**

* Adds organizational context
* Enables accountability and performance tracking by region


## Data Processing & Transformation

Before building the dashboard, the data undergoes several steps:

* **Data Cleaning**

  * Handling missing or inconsistent values
  * Standardizing categorical fields

* **Data Transformation (Power Query)**

  * Creating date hierarchies (Year, Month)
  * Formatting columns (dates, currency)

* **Data Modeling**

  * Establishing relationships between tables
  * Creating a **star schema** for efficient querying

## Key Metrics & Calculations

The dashboard relies on calculated measures (using DAX):

* **Total Sales** = SUM(Sales)
* **Total Profit** = SUM(Profit)
* **Total Orders** = DISTINCTCOUNT(Order ID)
* **Return Rate** = Returned Orders / Total Orders
* **Total Quantity** = SUM(Quantity)

These metrics enable aggregation across different dimensions such as time, region, and product category.

## Data Characteristics

* **Time Period:** 2011 – 2014
* **Nature:** Structured, transactional data
* **Granularity:** Order-level (each row represents a product within an order)
* **Scale:** Thousands of orders across multiple regions and markets

## Assumptions & Limitations

* Returns are treated as binary (Returned / Not Returned)
* External factors (economic trends, competition) are not included
* Profit is assumed to already account for costs (excluding shipping inefficiencies highlighted separately)

## Why This Data Matters

This dataset allows analysis across multiple business dimensions:

* **Time** → Trends and seasonality
* **Geography** → Regional performance
* **Products** → Category and sub-category insights
* **Customers** → Segment behavior
* **Returns** → Operational inefficiencies

It provides a **complete view of business performance**, enabling both strategic and operational decision-making.

## Detailed Chart Explanations & Insights

This section explains each visualization in the dashboard, including **what it shows, why it is used, and the insights derived from it**.

# Page 1: Global Sales Overview

### KPI Cards (Total Sales, Profit, Orders, Quantity)

* **What:** Aggregated business metrics
* **Why:** Provide a quick snapshot of overall performance
* **Insights:**

  * High sales (8.42M) but comparatively lower profit (977K) indicates **margin pressure**
  * Large number of orders (20.94K) suggests strong customer demand

### Sum of Sales by Month (Area Chart)

* **What:** Monthly sales trend over time
* **Why:** Identify seasonality and demand fluctuations
* **Insights:**

  * Sales peak in **November–December**, indicating holiday-driven demand
  * Noticeable dip mid-year → potential off-season
* **Business Use:**

  * Plan inventory and promotions around peak months

### Sum of Profit by Month (Area Chart)

* **What:** Monthly profit trend
* **Why:** Compare profitability against sales trends
* **Insights:**

  * Profit drops significantly around **July**, even when sales are stable
  * Indicates possible **high discounts or increased operational costs**
* **Business Use:**

  * Re-evaluate discount strategies and cost control during low-profit months

### Sales & Profit by Year (Combo Chart)

* **What:** Yearly comparison of sales (bars) and profit (line)
* **Why:** Understand long-term growth trends
* **Insights:**

  * Both sales and profit are increasing year-over-year
  * Profit growth is slower than sales → **declining margins**
* **Business Use:**

  * Focus on improving efficiency rather than just increasing sales

### Sales by Segment (Donut Chart)

* **What:** Distribution of sales across customer segments
* **Why:** Identify key customer groups
* **Insights:**

  * Consumer segment contributes over **50% of revenue**
  * Corporate and Home Office segments are underutilized
* **Business Use:**

  * Expand B2B strategies to diversify revenue sources

# Page 2: Regional & Market Analysis

### Sales & Profit by State (Map Visualization)

* **What:** Geographic distribution of sales and profit
* **Why:** Identify high-performing regions
* **Insights:**

  * High concentration in **Europe and North America**
  * Some regions generate sales but low profit → inefficiency
* **Business Use:**

  * Invest in high-performing regions and fix low-profit areas

### Sum of Profit by Market (Bar Chart)

* **What:** Profit contribution by market (APAC, EU, US, etc.)
* **Why:** Compare market-level performance
* **Insights:**

  * **APAC leads in profit**, followed by EU
  * Canada and Africa contribute very little
* **Business Use:**

  * Reassess strategy in underperforming markets

### Sum of Shipping Cost by Region (Horizontal Bar Chart)

* **What:** Shipping cost distribution across regions
* **Why:** Identify cost-heavy regions
* **Insights:**

  * Central region has the highest shipping cost
  * Indicates logistical inefficiencies
* **Business Use:**

  * Optimize warehouse placement or delivery routes

### Sum of Sales by Region (Area/Line Chart)

* **What:** Sales distribution across regions
* **Why:** Identify revenue concentration
* **Insights:**

  * A few regions dominate sales → **dependency risk**
* **Business Use:**

  * Expand into low-performing regions for balanced growth

# Page 3: Category & Product Analysis

### Sum of Sales by Category (Bar Chart)

* **What:** Sales comparison across categories
* **Why:** Identify top-performing product categories
* **Insights:**

  * Technology is the highest revenue generator
  * Office Supplies contributes the least
* **Business Use:**

  * Prioritize high-performing categories in marketing

### Sum of Sales by Sub-Category (Treemap)

* **What:** Sales distribution at sub-category level
* **Why:** Show contribution hierarchy
* **Insights:**

  * Phones, Chairs, and Copiers dominate sales
  * Follows **Pareto principle (80/20 rule)**
* **Business Use:**

  * Focus on top-performing products for revenue growth

### Product-Level Table

* **What:** Detailed view of product performance (Sales & Quantity)
* **Why:** Identify best-selling products
* **Insights:**

  * Smartphones and office chairs appear frequently
* **Business Use:**

  * Bundle or promote high-demand products

### Profit vs Discount by Sub-Category (Bar Chart)

* **What:** Profit comparison across sub-categories
* **Why:** Understand impact of pricing/discounting
* **Insights:**

  * Some high-sales categories yield lower profit
  * Indicates **over-discounting**
* **Business Use:**

  * Adjust discount strategy for better margins

# Page 4: Return Trends & Profit Impact

### Return Rate Card (9.75%)

* **What:** Percentage of returned orders
* **Why:** Measure product/service issues
* **Insights:**

  * Nearly **1 in 10 orders is returned**
* **Business Use:**

  * Reduce return rate to improve profitability

### Count of Returns by Year (Line Chart)

* **What:** Trend of returns over time
* **Why:** Identify growth in return behavior
* **Insights:**

  * Returns are steadily increasing
* **Business Use:**

  * Investigate root causes (quality, delivery, expectations)

### Profit by Return Status (Bar Chart)

* **What:** Profit comparison between returned and non-returned orders
* **Why:** Measure financial impact of returns
* **Insights:**

  * Returned orders generate minimal profit
* **Business Use:**

  * Returns significantly reduce margins

### Return Distribution (Pie Chart)

* **What:** Share of returned vs non-returned orders
* **Why:** Understand scale of returns
* **Insights:**

  * 94% not returned, but remaining 6% still impactful
* **Business Use:**

  * Even small return % can cause major losses at scale

### Returns by Category (Bar Chart)

* **What:** Return count across categories
* **Why:** Identify problematic product types
* **Insights:**

  * Office Supplies shows higher return volume
* **Business Use:**

  * Improve product quality or descriptions

### Returns by Region (Map)

* **What:** Geographic distribution of returns
* **Why:** Identify region-specific issues
* **Insights:**

  * Some regions show higher return density
* **Business Use:**

  * Investigate logistics or customer expectations in those regions

## Final Takeaway

Each visualization contributes to a **holistic understanding of business performance**, helping stakeholders:

* Track growth trends
* Identify inefficiencies
* Optimize product and regional strategies
* Reduce losses due to returns

