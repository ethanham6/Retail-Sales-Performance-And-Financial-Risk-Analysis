# Retail Sales Performance & Financial Risk Analysis

An end-to-end financial analytics and business intelligence project using PostgreSQL, DAX, and Power BI to evaluate retail sales performance, profitability, discount effectiveness, and financial risk.

## Project Overview

This project analyzes a synthetic retail transaction dataset covering January through December 2025. The objective is to transform raw transactional data into a validated business intelligence solution that supports financial performance monitoring and management decision-making.

The analysis focuses on revenue generation, product profitability, discount-related margin pressure, customer behavior, and store-level performance.

## Business Objectives

- Evaluate overall revenue and gross profit performance.
- Identify product profitability and revenue concentration risks.
- Assess the relationship between discounting and gross margins.
- Compare financial performance across store locations.
- Identify high-value customers and customer purchasing patterns.
- Develop actionable financial and operational recommendations.

## Tools & Technologies

| Technology | Application |
|---|---|
| PostgreSQL | Data exploration, cleaning, transformation, and financial analysis |
| Neon | Cloud-hosted PostgreSQL database |
| DBeaver | SQL development and database management |
| Power BI Desktop & Service | Interactive report development |
| DAX | Financial measures and analytical calculations |
| GitHub | Version control and project documentation |

## Dataset Overview

| Attribute | Value |
|---|---:|
| Reporting period | January–December 2025 |
| Original records | 500 |
| Cleaned records | 495 |
| Original columns | 11 |
| Analytics view columns | 16 |
| Unique customers | 146 |
| Product categories | 4 |
| Unique products | 12 |
| Store locations | 4 |

The dataset is synthetic and is intended to demonstrate an end-to-end analytical workflow rather than represent an actual company's financial performance.

## Project Workflow

### Phase 1 — Data Exploration

- Examined dataset structure and transaction granularity.
- Identified categorical, numerical, and date attributes.
- Reviewed transaction counts and reporting periods.
- Established initial data quality expectations.

### Phase 2 — Data Quality Assessment

- Identified five duplicate transaction records.
- Detected inconsistent categorical capitalization.
- Identified leading and trailing whitespace.
- Detected six invalid or missing payment method values.
- Evaluated numerical distributions and potential anomalies.

### Phase 3 — Data Cleaning & Transformation

- Removed duplicate transactions using SQL window functions.
- Standardized categorical values.
- Converted invalid payment method placeholders to NULL.
- Created reusable cleaned and analytical SQL views.
- Developed transaction-level financial calculations.

Financial calculations included:

- Gross revenue
- Discount amount
- Cost of goods sold
- Net revenue
- Gross profit

### Phase 4 — Business Intelligence

Developed a Power BI semantic model using a star schema consisting of:

- FactSales
- DimDate
- DimProduct
- DimCustomer
- DimStore
- DiscountMetrics — disconnected reporting helper table

The model contains four active one-to-many relationships and 47 DAX measures supporting financial reporting, time intelligence, contribution analysis, and discount comparisons.

Financial calculations and report interactions were tested through SQL reconciliation and functional validation.

### Phase 5 — Business Insights & Recommendations

Translated financial results into business findings, qualitative risk assessments, hypothetical sensitivity scenarios, and strategic recommendations.

## Key Financial Results

| Financial Metric | Result |
|---|---:|
| Gross Revenue | $242,579.00 |
| Total Discounts | $17,209.45 |
| Net Revenue | $225,369.55 |
| Cost of Goods Sold | $150,968.00 |
| Gross Profit | $74,401.55 |
| Gross Profit Margin | 33.01% |
| Total Orders | 495 |
| Unique Customers | 146 |
| Units Sold | 1,504 |
| Average Order Value | $455.29 |
| Revenue per Customer | $1,543.63 |
| Effective Discount Rate | 7.09% |

## Power BI Report

### 1. Executive Overview

Provides management with a high-level view of revenue, gross profit, financial trends, customer activity, and category-level performance.


### 2. Product Performance & Profitability

Evaluates product-level financial performance, revenue and profit contribution, profitability benchmarks, and category concentration.


### 3. Discount Impact & Profitability Risk

Compares discounted and non-discounted financial performance and identifies products experiencing discount-related margin pressure.


### 4. Customer & Store Performance

Analyzes geographic financial performance, customer spending, store profitability, and top revenue-generating customers.


## Semantic Model

The Power BI model uses a star schema with active single-direction relationships between dimension tables and FactSales. A disconnected helper table supports dynamic financial metric comparisons.


## Key Business Findings

### Product Concentration Risk

Electronics and Furniture account for approximately 96.28% of total net revenue, indicating substantial dependence on two product categories.

### Discount-Related Margin Pressure

Approximately 58.18% of orders received discounts. Discounted transactions generated greater net revenue but lower gross profit than non-discounted transactions, with a gross margin difference of approximately 9.26 percentage points.

### Laptop Profitability

Laptop sales accounted for approximately $9,548 in discounts, representing 55.48% of total discount expenditure. This identifies Laptop as a priority for further pricing and cost investigation.

### Geographic Performance

Asheville generated the highest revenue and gross profit. Raleigh achieved the highest gross margin, while Greensboro recorded the lowest revenue and highest effective discount rate.

### Revenue Volatility

May generated the highest monthly revenue at approximately $34,465, while December recorded the lowest at approximately $13,063.

## Strategic Recommendations

- Evaluate discount effectiveness using gross profit and transaction volume rather than revenue alone.
- Monitor product category concentration and investigate financially viable diversification opportunities.
- Review Laptop pricing, product costs, and promotional strategies.
- Investigate Greensboro's sales performance and customer spending patterns.
- Expand historical data collection to support financial planning and forecasting.

## Technical Skills Demonstrated

**SQL**

- Common table expressions
- Window functions
- JSONB-based data profiling
- Conditional aggregation
- Data cleaning and normalization
- Financial calculations
- Views
- Data quality validation

**Power BI & DAX**

- Star schema modeling
- Relationship management
- Filter context
- Financial KPI development
- Time intelligence
- Contribution analysis
- Dynamic measures using SWITCH and SELECTEDVALUE
- Conditional formatting
- Top N filtering
- Interactive report development

**Financial Analytics**

- Revenue and gross profit analysis
- Profit margin evaluation
- Discount-related financial risk
- Revenue concentration analysis
- Sensitivity analysis
- Management reporting

## Analytical Limitations

The project uses one year of synthetic transaction data. Operating expenses, inventory information, customer demographics, and external market conditions are unavailable.

Discount comparisons establish associations rather than causation. Financial sensitivity scenarios are hypothetical and depend on stated assumptions. Customer concentration shares require further quantitative analysis.

## Conclusion

This project demonstrates the complete analytical lifecycle, from raw data exploration and quality assessment to SQL transformation, semantic modeling, interactive financial reporting, and strategic business recommendations.

The resulting business intelligence solution provides a structured framework for monitoring retail financial performance and investigating potential profitability risks.
