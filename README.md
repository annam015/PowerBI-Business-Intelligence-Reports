# Power BI Business Intelligence Reports

The project focuses on **data modeling, transformation, DAX measures, interactive dashboards, and decision-oriented visual analytics**, using real-world inspired datasets.

---

## Projects Overview

### HR Analytics Report

The **HR Report** provides a comprehensive overview of workforce structure and supports management decisions related to human resources, diversity, and employment policies.

#### Data Sources
- `HR.xlsx`
  - Date
  - Employee
  - Ethnicity
- `Managers.xlsx`

#### Key Data Transformations
- Filtered employees hired in **2014**
- Standardized categorical fields:
  - Employment Type (`P` → Part Time, `F` → Full Time)
  - Pay Type (`H` → Hourly, `S` → Salaried)
- Merged Employee data with Ethnicity table
- Created relationships between Date and Employee tables
- Created **Age Group** column:
  - `<30`
  - `30–50`
  - `>50`

#### DAX Measures
- Number of Female / Male Employees
- Total Employees
- Employees Under 26
- Gender distribution percentages
- Part-Time vs Full-Time Employees

#### Key Visualizations
- Gender distribution by **ethnicity and region**
- Employment type distribution with **average age**
- Gender equity across age groups
- Hourly vs salaried employees
- Gauge indicators for gender balance
- KPI for young employees (<26)
- Slicers and bookmarks for dynamic filtering
- Analytics visual for relationships between employment type, ethnicity, gender, and pay type

---

### Superstore Sales Analysis Report

The **Superstore Report** analyzes sales performance, customers, profitability, and logistics efficiency across multiple dimensions.

#### Data Sources
- `Superstore.xlsx`
  - Sales 2013
  - Sales 2014
  - Locations
  - Products

#### Key Data Transformations
- Appended Sales 2013 & Sales 2014 into a single `Sales` table
- Removed unnecessary technical columns
- Calculated **Days to Deliver**
- Cleaned and standardized product data

#### DAX Measures
- Number of Customers
- Sales Amount
- Average Quantity per Order
- Total Quantity Ordered
- Total Sales per Customer

#### Bookmarks
- **Sales Bookmark**
- **Customers Bookmark**
Each includes slicers for:
- Segment
- Category
- Year

#### Key Visualizations
- KPI dashboards for Sales and Customers with fixed targets
- Treemap analysis:
  - Profit by Product
  - Sales by Customer
- Geographic maps:
  - Profit by City
  - Customers by City
- Tables with conditional formatting
- Delivery mode distribution
- Customer segmentation analysis
- Analytics visuals for delivery performance optimization

---

## Tools & Technologies

- Power BI Desktop
- Power Query
- DAX
- Data Modeling
- Bookmarks & Tooltips
- Interactive Dashboards