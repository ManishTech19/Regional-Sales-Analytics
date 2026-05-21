# USA Regional Sales Analytics

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-orange)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-green)

## Overview

This project analyzes Acme Co.'s regional sales performance across the United States from 2014–2018 using Python and Power BI. The analysis focuses on identifying revenue drivers, profit trends, product performance, customer behavior, and regional sales opportunities.

The project combines Exploratory Data Analysis (EDA), feature engineering, business intelligence reporting, and interactive dashboards to generate actionable business insights.

---

## Project Highlights

* Analyzed 64,000+ sales transactions across the United States from 2014–2018.
* Integrated data from 6 business datasets including sales, customers, products, regions, and budgets.
* Performed data cleaning, validation, feature engineering, and exploratory data analysis using Python.
* Created business metrics including Profit, Profit Margin %, Total Cost, and Time-Based KPIs.
* Built an interactive multi-page Power BI dashboard for executive reporting and decision-making.
* Conducted geographic sales analysis using state-level and regional performance metrics.
* Identified revenue drivers, product profitability patterns, channel performance, and customer trends.
* Generated actionable recommendations for pricing strategy, market expansion, budget planning, and revenue growth.

---

## Business Problem

Analyze Acme Co.'s sales performance to:

* Identify top-performing products and sales channels.
* Understand regional and customer-level sales patterns.
* Evaluate profitability across products and markets.
* Detect seasonal trends and anomalies.
* Compare performance against budget targets.
* Support strategic decisions related to pricing, marketing, and expansion.

---

## Dashboard Features

### Executive Overview & Trends

* Revenue and Profit KPIs
* Monthly Sales Trends
* Budget vs Actual Analysis
* Revenue Growth Tracking

### Geographic & Customer Insights

* State-wise Revenue Analysis
* Regional Performance Comparison
* Customer Distribution
* High-Value Customer Identification

### Product & Channel Performance

* Product Revenue Analysis
* Profitability Tracking
* Sales Channel Comparison
* Product Ranking and Contribution Analysis

---

## Dashboard Preview

### Executive Overview & Trends

![Executive Overview & Trends](images/executive-overview\&trends.png)

### Geographic & Customer Insights

![Geographic & Customer Insights](images/geographic\&customer-insights.png)

### Product & Channel Performance

![Product & Channel Performance](images/Product\&channel-performance.png)

---

## Dataset

The project uses an Excel workbook consisting of six related datasets.

| Dataset       | Records | Description                            |
| ------------- | ------- | -------------------------------------- |
| Sales Orders  | 64,104  | Transaction-level sales data           |
| Customers     | 175     | Customer information                   |
| Products      | 30      | Product catalog                        |
| Regions       | 994     | Geographic and demographic information |
| State Regions | 49      | State-to-region mapping                |
| 2017 Budgets  | 30      | Product budget targets                 |

---

## Tools & Technologies

### Programming & Analysis

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly

### Business Intelligence

* Power BI Desktop

### Data Source

* Microsoft Excel

---

## Methodology

### 1. Data Collection

* Loaded data from six Excel worksheets.
* Validated schema consistency across datasets.

### 2. Data Cleaning

* Handled missing values.
* Standardized column names.
* Corrected data types.
* Validated duplicate records.

### 3. Data Preparation

* Merged customer, product, region, and budget datasets.
* Built a consolidated analytical dataset.

### 4. Feature Engineering

Created additional business metrics:

* Profit
* Total Cost
* Profit Margin (%)
* Month Number
* Month Name
* Year-based Aggregations

### 5. Exploratory Data Analysis

Performed:

* Univariate Analysis
* Bivariate Analysis
* Correlation Analysis
* Geographic Analysis
* Product Performance Analysis
* Customer Segmentation Analysis

### 6. Dashboard Development

Designed an interactive Power BI dashboard featuring:

* KPI Cards
* Trend Analysis
* Geographic Visualizations
* Product Performance Monitoring
* Customer Insights

---

## Key Insights

### Revenue Trends

* Revenue remained relatively stable between approximately $23M–$26.5M across most periods.
* A noticeable decline occurred during early 2017, suggesting a potential business disruption.

### Sales Channels

* Wholesale contributed 54% of total sales.
* Distributors accounted for 31%.
* Exports contributed 15%, indicating future growth potential.

### Product Performance

* Product 26 generated the highest revenue (~$118M).
* Product 25 followed closely (~$110M).
* Lower-performing products generated between ~$52M–$57M.

### Profitability

* Profit margins ranged from approximately 18% to 60%.
* Higher-priced products did not consistently produce higher margins.

### Regional Performance

* California generated the highest revenue (~$230M).
* Texas, Florida, and Illinois formed the next strongest markets.
* Several states exhibited strong order volume but lower revenue efficiency.

---

## Business Recommendations

### Product Strategy

* Expand successful pricing strategies from top-performing products.
* Review low-margin products for optimization opportunities.

### Geographic Expansion

* Increase investment in high-growth regions.
* Explore untapped opportunities in lower-performing states.

### Export Growth

* Expand distributor partnerships in international markets.
* Strengthen export-focused sales initiatives.

### Seasonal Planning

* Investigate the revenue decline observed in early 2017.
* Allocate marketing budgets around historically stronger periods.

### Performance Monitoring

* Use dashboard KPIs to continuously track sales, profitability, and customer growth.

---

## Project Structure

```text
USA-Regional-Sales-Analytics/
│
├── EDA_Regional_Sales_Analysis.ipynb
├── Regional Sales Dataset.xlsx
├── SALES REPORT.pbix
├── Sales_data(EDA Exported).csv
├── README.md
│
├── images/
│   ├── executive-overview&trends.png
│   ├── geographic&customer-insights.png
│   └── Product&channel-performance.png
│
```

---

## How to Run

### Clone Repository

```bash
git clone <repository-url>
cd USA-Regional-Sales-Analytics
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Notebook

```bash
jupyter notebook EDA_Regional_Sales_Analysis.ipynb
```

### Open Dashboard

Open:

```text
SALES REPORT.pbix
```

using Power BI Desktop.

---

## Skills Demonstrated

* Data Cleaning
* Data Validation
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Data Visualization
* Power BI Dashboard Development
* KPI Development
* Business Intelligence Reporting
* Geographic Data Analysis
* Customer Analytics
* Product Performance Analysis
* Sales Analytics
* Business Insight Generation
* Data Storytelling
