🏦 Bank Customer Analytics Dashboard (Power BI)
📌 Project Overview

This project focuses on building an end-to-end Bank Customer Analytics system using Power BI to analyze customer demographics, behavior, profitability, and risk.
The goal is to help banks make data-driven decisions related to customer retention, risk management, and targeted marketing.

🎯 Objectives

Understand customer demographics and behavior

Segment customers using RFM (Recency, Frequency, Monetary) analysis

Identify high-value, at-risk, and lost customers

Analyze profitability vs risk using simulated credit scores

Provide interactive dashboards for business insights

🧩 Dataset Overview

The dataset includes:

Customer details (DOB, gender, location)

Transaction details (amount, date, time)

Account balance and monetary values

🧹 Data Cleaning & Preparation

Removed invalid and extreme CustomerDOB values as they had negligible impact on analysis

Converted TransactionDate and TransactionTime from text to proper date/time data types

Split data into a Fact table (Transactions) and a Dimension table (Customers) to reduce redundancy and improve query performance

📊 Dashboard Pages & Key Insights
1️⃣ Customer Demographic Analysis

Majority of customers are male (≈72%)

30–45 age group dominates the customer base

Metro cities like Bangalore, Mumbai, and New Delhi have the highest customer concentration

2️⃣ Customer Behaviour Insights

Weekdays and evening hours show peak transaction activity

Customers aged 30–45 contribute the highest transaction value

Clear trends in transaction volume over time

3️⃣ Customer Segmentation Analysis (RFM)

Customers segmented into Champions, Loyal, New, At Risk, and Lost

At-Risk customers generate the highest revenue

Champions show the highest frequency and average monetary value

4️⃣ Profitability & Risk Indicators

Added simulated Credit Score and Risk Levels

Majority of customers fall under High Risk

Medium Risk customers maintain higher account balances than High Risk customers

Identified high-revenue but high-risk customers for proactive monitoring

🛠 Tools & Technologies

Power BI – Data modeling, DAX, dashboards

Power Query – Data cleaning and transformation

DAX – RFM scoring, KPIs, measures

🚀 Key Outcomes

Identified high-value customers for retention strategies

Enabled early risk detection using credit score simulation

Delivered an interactive, business-ready analytics dashboard

Provided insights to support customer loyalty and smarter risk management

🔮 Future Enhancements

Validate RFM thresholds with domain experts

Integrate segmentation and risk data into CRM systems

Launch targeted marketing campaigns based on insights

Add predictive modeling for churn and default risk

📷 Dashboard Preview
<img width="1094" height="702" alt="Screenshot 2025-12-13 114118" src="https://github.com/user-attachments/assets/6b459712-208b-457c-854e-750f4ad92667" />
<img width="1097" height="707" alt="Screenshot 2025-12-13 032456" src="https://github.com/user-attachments/assets/c86c95cd-2f12-4c92-9ec9-8045720e6be6" />
<img width="1097" height="708" alt="Screenshot 2025-12-13 032408" src="https://github.com/user-attachments/assets/cfb5861f-dfa4-4cd6-b1dc-ce75ec6bcb8f" />
<img width="1099" height="708" alt="Screenshot 2025-12-13 025140" src="https://github.com/user-attachments/assets/39cf385c-2e42-4bcc-a5fb-fcb06db60761" />
<img width="1102" height="707" alt="Screenshot 2025-12-13 024525" src="https://github.com/user-attachments/assets/ec81a5bf-628d-431d-9375-b936efc7dd48" />


Screenshots of all dashboards are included in the repository.
