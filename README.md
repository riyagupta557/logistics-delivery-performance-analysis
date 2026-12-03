# 🚚 Logistics Delivery Performance Dashboard

**An end-to-end data analytics project analyzing delivery performance to identify late-delivery patterns and improve delivery reliability at Olist, Brazil.**


![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

---

**📑 Table of Contents**

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Business Questions](#-business-questions)
4. [Dataset Description](#-dataset-description)
5. [Tools & Technologies](#-tools--technologies)
6. [Project Workflow](#-project-workflow)
7. [Data Cleaning & Validation](#-data-cleaning--validation)
8. [SQL Analysis](#-sql-analysis)
9. [Power BI Dashboard](#-power-bi-dashboard)
10. [Key Insights](#-key-insights)
11. [Business Recommendations](#-business-recommendations)
12. [Conclusion](#-conclusion)
13. [Repository Structure](#-repository-structure)

---

## 📌 Project Overview

This project analyzes Olist's delivery performance to understand the frequency, patterns, and potential causes of late deliveries. It uses data cleaning, SQL analysis, and Power BI visualizations to identify delivery-related operational issues.

## 🎯 Business Problem

Olist, a Brazilian e-commerce marketplace, faces challenges in maintaining reliable delivery timelines, with some customer orders arriving later than their estimated delivery dates. Delays may vary across delivery regions, seller locations, and product categories, while missed shipping handover deadlines may further affect delivery performance. These delays can negatively affect customer satisfaction and make it difficult to maintain consistent delivery reliability across the marketplace.

## ❓ Business Questions

- How frequently are orders delivered late, and how has the late-delivery rate changed over time?
- Which customer states and cities experience the highest late-delivery rates?
- Which seller locations have the poorest delivery performance?
- Are missed seller shipping handover deadlines associated with late deliveries?
- Which product categories experience the highest late-delivery rates and longest delivery times?
- How are late deliveries associated with customer review scores?
- Which regions and seller locations should be prioritized for delivery-performance improvement?

## 📂 Dataset Description

**Source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)

The dataset contains nine related tables covering orders, customers, sellers, products, payments, reviews, and delivery-related information.

- **Coverage:** 2016–2018
- **Orders Table:** 99,441 records
- **Structure:** Multiple related tables connected through common identifiers.

**Explore the dataset and tables:** [Data Folder](data/README.md)

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Initial data inspection |
| Power Query | Data cleaning and transformation |
| PostgreSQL | Data validation and SQL analysis |
| Power BI | Data modelling, DAX calculations and dashboard development |

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[Data Preparation] --> B[Data Cleaning]
    B --> C[SQL Analysis]
    C --> D[Data Modelling]
    D --> E[Power BI Dashboard]
    E --> F[Insights & Recommendations]
```

## 🧹 Data Cleaning & Validation

Data was inspected and prepared using Excel and Power Query to improve consistency and reliability. This included handling missing values, duplicates, data types, and inconsistencies, followed by SQL-based data validation.

📄 **Detailed Documentation:** [Data Cleaning & Validation](data/README.md)

## 🗄️ SQL Analysis

PostgreSQL was used to create a relational data model connecting the seven selected tables through primary and foreign keys.

**Data Model:**

![Data Model](power_bi/01_data_model.png)

### Business Queries

SQL queries were written to analyze:

- Overall delivery performance and yearly trends.
- Seller handover delays and their relationship with late deliveries.
- Product category and delivery-time performance.
- Regional and seller-location delivery performance.
- Customer satisfaction across delivery delay groups.

📁 **Explore SQL Queries:** [SQL Analysis Folder](sql/)

## 📊 Power BI Dashboard

Developed a four-page interactive Power BI dashboard to analyze delivery performance across key business dimensions.

### 1. Executive Overview

Provides an overall view of delivery performance, including total orders, delivered orders, late orders, on-time orders, average delivery time and monthly delivery trends.

![Executive Overview](power_bi/02_executive_overview.png)

### 2. Seller Handover & Delivery Performance

Examines the relationship between missed seller handover deadlines and late deliveries, while identifying underperforming seller states and cities.

![Seller Handover & Delivery Performance](power_bi/03_seller_handover_delivery_performance.png)

### 3. Product Category Analysis

Analyzes delivery performance across product categories, highlighting high late-delivery rates, longer delivery times and the impact of parcel weight.

![Product Category Analysis](power_bi/04_product_category.png)

### 4. Geographic & Customer Satisfaction Analysis

Explores regional delivery performance, compares same-state and cross-state deliveries, examines customer review scores across delay groups and identifies priority states for improvement.

![Geographic & Customer Satisfaction Analysis](power_bi/05_geographic_and_customer_satisfaction.png)

📊 **Explore the complete dashboard:** [Dashboard.pdf](power_bi/dashboard.pdf)

📄 **Explore the Power BI file:** [PBIX](power_bi/readme.md)


## 💡 Key Insights

- **Delivery Performance:** 8.1% of delivered orders were late, with the late-delivery rate increasing from 1.5% in 2016 to 9.4% in 2018.
- **Seller Handover Delays:** 27% of late orders were associated with missed handover deadlines. Late rates reached 44.8% when handover was delayed by more than 3 days.
- **Seller Locations:** São Luís (MA) recorded the highest seller-city late-delivery rate at 23.2%, compared with the overall rate of 8.1%.
- **Product Categories:** Audio had the highest late-delivery rate (12.9%), while Office Furniture recorded the longest average delivery time.
- **Customer Satisfaction:** Average review scores dropped from 4.29 for on-time/early deliveries to 1.71 for orders delayed by more than 15 days.
- **Regional Performance:** Cross-state orders had a higher late-delivery rate (9.3%) than same-state orders (6.1%). RJ, BA and SC were identified as priority states.

## 🚀 Business Recommendations

- **Reduce Seller Dispatch Delays:** Set stricter dispatch targets for sellers with handover delays exceeding 3 days.
- **Target Underperforming Locations:** Investigate seller operations in São Luís (MA) and other high-delay cities to identify dispatch bottlenecks.
- **Optimize Category-Wise Shipping:** Assign suitable carriers and realistic delivery timelines for Audio, Office Furniture and heavier parcels.
- **Improve Cross-State Logistics:** Review carrier routes and transportation partners for RJ, BA and SC.
- **Prioritize Delayed Orders:** Flag orders approaching or exceeding estimated delivery dates and coordinate with carriers to prevent prolonged delays.


## 🏁 Conclusion

The analysis revealed that delivery delays are a recurring challenge for Olist, with 8.1% of delivered orders arriving late and late-delivery rates increasing over the years. Seller handover delays, underperforming delivery locations and category-specific logistics challenges are key areas associated with poor delivery performance.

**Way Forward:** Olist should prioritize seller dispatch monitoring, optimize regional and category-wise logistics, and continuously track delivery performance to improve delivery reliability and customer satisfaction.

## 📁 Repository Structure

```text
Logistics-Delivery-Performance-Dashboard/
│
├── data/
│   ├── .gitkeep
│   └── README.md
│
├── power_bi/
│   ├── .gitkeep
│   ├── 01_data_model.png
│   ├── 02_executive_overview.png
│   ├── 03_seller_handover_delivery_performance.png
│   ├── 04_product_category.png
│   ├── 05_geographic_and_customer_satisfaction.png
│   ├── dashboard.pdf
│   └── readme.md
│
├── sql/
│   ├── 01_SCHEMA.sql
│   ├── 02_Data_validation.sql
│   ├── 03_Overall_delivery_performance.sql
│   ├── 04_Seller_handover_delays.sql
│   ├── 05_Product_Category_Analysis.sql
│   ├── 06_Regional_delivery_performance.sql
│   └── 07_Customer_satisfaction.sql
│
└── README.md
```

---

**👩‍💻 Author:** Riya Gupta

**🔗 GitHub:** [github.com/riyagupta557](https://github.com/riyagupta557)

💼 **LinkedIn:** [Add LinkedIn Profile URL](#)
