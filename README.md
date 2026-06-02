# 🚴 AdventureWorks Sales Analytics Dashboard — Power BI

A comprehensive 4-page Power BI dashboard built on the 
AdventureWorks dataset to analyze sales performance, 
customer behavior, geographic distribution, and 
product-level profitability.

---

## 📊 Data Cleaning — Power Query

Raw data was transformed and cleaned using **Power Query**:

- Removed duplicates and null values from Sales & Returns data
- Standardized date formats across all date columns
- Created conditional columns for Customer Priority & 
  Education Category
- Merged Product Subcategories and Categories into 
  Product Lookup
- Built a Calendar Lookup table using M language for 
  full time intelligence support

---

## 🗃️ Data Modeling

<img width="1738" height="776" alt="Data Modeling" src="https://github.com/user-attachments/assets/59d0c27b-1ff3-429e-9bf3-5aac57a21a96" />

The data model follows a **Star Schema** design:

### Fact Tables
- **Sales Data** — Core transactional table containing:
  `Customer Key`, `Order Date`, `Order LineItem`,
  `Order Number`, `Order Quantity`, `Product Key`,
  `Stock Date`, `Territory Key`

- **Returns Data** — Product return records containing:
  `Product Key`, `Return Date`, `Return Quantity`,
  `Territory Key`

### Dimension (Lookup) Tables

| Table | Key Fields |
|-------|-----------|
| **Calendar Lookup** | Date, Day Name, Start of Month, Start of Week, Weekday |
| **Customer Lookup** | Customer Key, Age, Annual Income, Customer Name, Customer Priority, Domain, Education Level, Email |
| **Territory Lookup** | Sales Territory Key, Continent, Country, Region |
| **Product Lookup** | Product Key, Model Name, Product Color, Product Cost, Product Name, Product Price, Product Size, Product SKU, Discounted Price |
| **Product Subcategories Lookup** | Product Subcategory Key, Product Category Key, Subcategory Name |
| **Product Categories Lookup** | Product Category Key, Category Name |

### Supporting Tables
- **_DAX Table** — Centralized measures table (`% of All Orders`)
- **Price Adjustment %** — What-if parameter table for 
  dynamic price simulation
- **Product Selection Metrics** — Field parameter table 
  for dynamic metric switching
- **Customer Metric Selection** — Field parameter for 
  dynamic customer KPI toggle

### Relationships
| From | To | Cardinality |
|------|----|-------------|
| Calendar Lookup (Date) | Sales Data (Order Date) | One-to-Many |
| Calendar Lookup (Date) | Returns Data (Return Date) | One-to-Many |
| Customer Lookup (Customer Key) | Sales Data (Customer Key) | One-to-Many |
| Territory Lookup (Sales Territory Key) | Sales Data (Territory Key) | One-to-Many |
| Territory Lookup (Sales Territory Key) | Returns Data (Territory Key) | One-to-Many |
| Product Lookup (Product Key) | Sales Data (Product Key) | One-to-Many |
| Product Lookup (Product Key) | Returns Data (Product Key) | One-to-Many |
| Product Subcategories (Subcategory Key) | Product Lookup (Product Key) | One-to-Many |
| Product Categories (Category Key) | Product Subcategories (Category Key) | One-to-Many |

---


### Page 1 — 📈 Executive Dashboard

<img width="1483" height="839" alt="Execute Page" src="https://github.com/user-attachments/assets/7d98527a-c73b-42be-a758-b0c3b40e2767" />


> **Purpose:** High-level business performance summary 
> for executive decision-making.

**Key KPIs:**
- 💰 **Revenue:** $24.91M
- 📦 **Profit:** $10.46M
- 🛒 **Orders:** 25.16K
- 🔁 **Return Rate:** 2.17%

**Visuals:**
- 📈 **Revenue Trend** — Line chart tracking monthly 
  revenue from Jan 2020 to Jan 2023, highlighting 
  growth trajectory
- 📊 **Orders by Category Name** — Horizontal bar chart 
  comparing Accessories, Bikes, and Clothing order volumes
- 📋 **Product Performance Table** — Detailed breakdown 
  of top products by Revenue, Orders, and Return Rate 
  with conditional formatting
- 🔢 **Monthly KPI Cards** — Monthly Revenue ($1.83M), 
  Monthly Orders, and Monthly Returns with MoM comparison
- 🏷️ **Most Ordered & Most Returned Product Type** — 
  Quick-glance highlight cards showing Tires & Tubes 
  (most ordered) and Shorts (most returned)

**Insight Highlight:**
Consistent revenue growth observed from mid-2021 onward,
with Accessories dominating order volume across categories.

---

### Page 2 — 👥 Customer Detail


<img width="1373" height="773" alt="Customer Page" src="https://github.com/user-attachments/assets/e1ab1622-32bd-497a-9999-3593fd661aa9" />


> **Purpose:** Deep-dive into customer demographics, 
> segments, and top revenue contributors.

**Key KPIs:**
- 👤 **Total Customers:** 17.4K
- 💵 **Avg Revenue per Customer:** $1,431

**Toggle Options:** 2020 | 2021 | 2022 year filters
**Metric Toggle:** Total Customers / Avg Revenue per Customer

**Visuals:**
- 📊 **Total Orders by Occupation** — Horizontal bar 
  chart showing orders across Professional, Skilled 
  Manual, Management, Clerical, and Manual segments
- 🍩 **Total Orders by Income Level** — Donut chart 
  segmenting customers into Low, Average, and High 
  income tiers
- 📈 **Total Customers & Avg Revenue Trend** — Dual-axis 
  line chart by Start of Week tracking customer count 
  and revenue per customer over time
- 🏆 **Top 50 Customers by Revenue Table** — Ranked list 
  showing Customer Key, Name, Total Orders, and Total 
  Revenue with highlighting
- 🥇 **Top Customer Card** — Spotlight on 
  **Mr. Maurice Shan** with $12.41K revenue and 6 orders

**Insight Highlight:**
Professional-occupation customers generate the highest 
order volume. High-income customers contribute 
disproportionately to average revenue per customer.

---

### Page 3 — 🗺️ Geographic Distribution

<img width="1402" height="800" alt="Map" src="https://github.com/user-attachments/assets/b3d52bc6-4d75-4612-9d75-2bcb9f44e458" />


> **Purpose:** Visualize order distribution across 
> global regions and continents.

**Region Filter Tabs:** Select All | Europe | 
North America | Pacific

**Visuals:**
- 🗺️ **Country Wise Order Distribution Map** — 
  Interactive filled/bubble map displaying order 
  concentration across:
  - 🌎 **North America** — Largest bubble, highest 
    order volume
  - 🌍 **Europe** — Strong presence across multiple 
    countries
  - 🌏 **Pacific** — Australia visible as key market
  - Regions like Asia, Africa, South America show 
    minimal to no activity

**Insight Highlight:**
North America dominates global order distribution, 
followed by Europe. The Pacific region (primarily 
Australia) represents a growing market opportunity.

---

### Page 4 — 🔧 Product Detail (What-If Analysis)

<img width="1370" height="771" alt="Product Page" src="https://github.com/user-attachments/assets/9a5c1a52-ef05-4bc5-a3da-c25715b33fa0" />


> **Purpose:** Product-level deep dive with dynamic 
> price adjustment simulation and metric selection.

**Selected Product:** Mountain Bottle Cage *(drillthrough 
enabled — works for any product)*

**Key KPI Gauges:**
- 📦 **Monthly Orders vs Target:** 204 / 209
- 💰 **Monthly Revenue vs Target:** $4.13K / $4.18K
- 📈 **Monthly Profit vs Target:** vs $2.61K

**Interactive Controls:**
- 🎚️ **Price Adjustment % Slider** — What-if parameter 
  (current: 0.30) to simulate revenue/profit impact of 
  pricing changes
- 📋 **Product Selection Metric Toggle** — Switch between 
  Orders, Revenue, Profit, Returns, Return % dynamically

**Visuals:**
- 📈 **Profit and Adjusted Profit by Start of Month** — 
  Dual line chart comparing actual profit vs 
  price-adjusted profit from Jan–Jun 2022
- 📊 **Orders, Revenue, Profit, Returns & Return % by 
  Start of Month** — Multi-line trend chart with 
  dynamic metric selection for Jan–Jun 2022

**Insight Highlight:**
The what-if price adjustment tool allows stakeholders to 
instantly simulate how a price change impacts profitability 
without altering the underlying data — a powerful tool 
for pricing strategy decisions.

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|------|-------|
| **Power BI Desktop** | Dashboard development & publishing |
| **Power Query (M)** | Data cleaning & transformation |
| **DAX** | Custom measures, KPIs & calculated columns |
| **Star Schema** | Data modeling approach |
| **What-If Parameters** | Dynamic price simulation |
| **Field Parameters** | Dynamic metric/visual switching |

---

## 🚀 How to Use

1. Clone this repository
2. Open `AdventureWorks_Dashboard.pbix` in Power BI Desktop
3. Update data source paths if prompted
4. Use page navigation tabs to explore all 4 report pages
5. On Page 4, drag the Price Adjustment slider to simulate 
   pricing scenarios

---

## 📁 Repository Structure
