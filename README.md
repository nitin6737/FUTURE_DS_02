Customer Retention & Churn Analysis Using Power BI

📌 Project Overview

This project focuses on analysing customer retention and churn patterns using Microsoft Power BI. An interactive dashboard was developed using a sample dataset containing 70 customer records.

The dashboard helps understand customer behaviour, identify active and churned customers, analyse subscription patterns, and monitor important business performance indicators.

🎯 Project Objectives

- Analyse customer retention and churn.
- Identify active and churned customers.
- Calculate the customer churn rate.
- Analyse subscription plans and contract types.
- Understand customer age groups and payment methods.
- Monitor average customer tenure.
- Analyse total monthly revenue.
- Create an interactive Power BI dashboard.

🛠️ Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- DAX (Data Analysis Expressions)
- Data Visualization

📊 Dataset Description

- Dataset Source: Downloaded Sample Dataset
- Total Customer Records: 70
- Main data fields used:
  - Customer ID
  - Age
  - Churn Status
  - Subscription Plan
  - Contract Type
  - Payment Method
  - Monthly Charges
  - Tenure (Months)
  - Join Date
  - Region

📈 Key Performance Indicators (KPIs)

KPI| Result
Total Customers| 70
Active Customers| 51
Churned Customers| 19
Churn Rate| 27.14%
Average Tenure| 19.07 Months
Total Monthly Revenue| ₹67K

📉 Dashboard Visualizations

The Power BI dashboard includes:

1. Churn Status – Donut Chart
2. Subscription Plan – Pie Chart
3. Contract Type – Bar Chart
4. Payment Method – Donut Chart
5. Age Group – Column Chart
6. Churn Rate – Gauge Chart
7. Region-wise Churn – Column Chart
8. Customer Churn – Funnel Chart
9. Decomposition Tree
10. Monthly Customer Activity – Line Chart
11. Subscription Plan Trends – Ribbon Chart

🎛️ Interactive Slicers

The dashboard includes five interactive slicers:

- Subscription Plan
- Churn Status
- Contract Type
- Payment Method
- Age Group

These slicers help users explore customer data based on different categories.

🧮 DAX Measures

Some of the DAX measures used in this project:

Total Customers

Total Customers = COUNTROWS(Customer_Data)

Active Customers

Active Customers =
CALCULATE(
    COUNTROWS(Customer_Data),
    Customer_Data[Churn Status] = "Active"
)

Churned Customers

Churned Customers =
CALCULATE(
    COUNTROWS(Customer_Data),
    Customer_Data[Churn Status] = "Churned"
)

Churn Rate

Churn Rate =
DIVIDE(
    [Churned Customers],
    [Total Customers],
    0
)

Average Tenure

Average Tenure =
AVERAGE(Customer_Data[Tenure (Months)])

Total Monthly Revenue

Total Monthly Revenue =
SUM(Customer_Data[Monthly Charges])

🔍 Key Findings

- The dataset contains 70 customers.
- 51 customers are active.
- 19 customers have churned.
- The overall churn rate is 27.14%.
- Average customer tenure is 19.07 months.
- Total monthly revenue is ₹67K.

📚 Learning Outcomes

Through this project, I gained practical experience in:

- Data analysis and exploration.
- Working with Microsoft Power BI.
- Creating DAX measures and calculated columns.
- Designing interactive dashboards.
- Using different data visualization techniques.
- Analysing customer retention and churn metrics.

🏢 Internship Details

- Organization: Future Interns
- Internship Domain: Data Science and Analytics
- Duration: 1 Month

👨‍🎓 Student Details

- Name: Nitin S
- College: SNS College of Engineering

🏁 Conclusion

This project demonstrates how Power BI can transform customer data into meaningful visual insights. The interactive dashboard provides a clear overview of customer retention, churn rate, subscription patterns, customer tenure, and monthly revenue.

It helped me improve my practical skills in data analytics, DAX, and dashboard development.

---

Thank you for visiting my project!
