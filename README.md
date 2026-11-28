#  Retail Sales Performance & Customer Segmentation Dashboard

##  Project Overview
This interactive two-page Power BI report analyzes **3 years of retail sales data (January 2023 – December 2025)** across **10,000 orders** and **~3,000 customers**. The project tracks overall revenue and profitability while applying **RFM (Recency, Frequency, Monetary) Analysis** to segment customers and identify high-value retention opportunities.

* **Tools Used:** Power BI Desktop, Power Query (Data Cleaning), DAX (RFM Scoring & KPIs)
* **Dataset:** Retail Sales Dataset (`10K` transactions across 5 product categories and 5 regions)

---

##  Dashboard Preview

### Page 1: Customer Segmentation Analytical Insight
![Customer Segmentation Analytical Insight](customer-segmentation.png)

### Page 2: Sales Performance & Business Insights
![Sales Performance & Business Insights](sales-performance.png)

##  Key Insights & Findings

### 1. Executive Performance Overview
* **Overall Revenue & Profitability:** Generated **$189.29M in Total Revenue** and **$31.44M in Total Profit**, achieving a healthy overall **Profit Margin of 16.61%** across **10K orders**.
* **Consistent Order Volume:** Monthly order volume remained steady between **250 and 320 orders per month** from 2023 through 2025, showing a stable customer purchasing cadence.
* **Seasonal Revenue Volatility:** While order counts stayed consistent, monthly revenue fluctuated between **~3.8M and 6.5M**, driven by big-ticket purchases rather than order volume spikes.

### 2. Category & Regional Breakdown
* **Category Dominance:** **Electronics** (~$92M) and **Home Appliances** (~$83M) are the primary revenue and profit engines, together accounting for **over 90% of total sales**. **Fashion**, **Beauty**, and **Books** contribute significantly smaller shares.
* **Balanced Regional Performance:** Revenue is evenly distributed across major territories—led by **West ($39M)**, followed closely by **Central ($38M)**, **North ($38M)**, **East ($38M)**, and **South ($35M)**, with **$1M** tied to unmapped/unknown regions.

### 3. Customer RFM Segmentation
* **Customer Base Distribution:** Out of **2.899K segmented customers**, the majority fall into **Others (67.78% / 1.97K)**, followed by **Potential Loyalists (15.11% / 0.44K)**, **At Risk (11.42% / 0.33K)**, and **Loyal Customers & Champions (~5.6%)**.
* **Top VIP Accounts:** High-value individual accounts such as **`CUST12712`**, **`CUST12944`**, and **`CUST11618`** each generated nearly **$0.4M–$0.45M** in revenue.
* **Actionable Business Recommendations:**
  * **Retention Campaigns:** Target the **11.42% "At Risk"** segment (which drives a sizable block of historical revenue) with personalized win-back discounts.
  * **Data Hygiene:** Audit and resolve missing region tags (`Unknown Region` = $1M) and negative unit prices/missing values observed in raw order records to improve reporting accuracy.

---

## 📂 Repository Files
* **`Customer_Segmentation_Sales_Dashboard.pbix`** – Complete Power BI Desktop report file with data model, DAX measures, and visuals.
* **`Customer_Segmentation_Sales_Dashboard.pdf`** – Static PDF export of both dashboard pages.
* **`sales_data.csv`** – Raw retail transaction dataset used for analysis.

---

##  How to View & Interact
1. **Quick Preview:** View the embedded dashboard screenshots above or click the **`.pdf`** file in this repository to inspect the report directly in your browser.
2. **Interactive Exploration:** Download the **`.pbix`** file and open it in the free [Power BI Desktop](https://microsoft.com) app to filter by customer segment, region, and category.
