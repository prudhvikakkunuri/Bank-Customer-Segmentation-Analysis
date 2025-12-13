# 🏦 Bank Customer Analytics & Risk Intelligence Dashboard (Power BI)

## 📌 Overview
This project is a comprehensive **Bank Customer Analytics system built using Power BI**, designed to analyze **customer profitability, risk exposure, segmentation, behavior, and demographics** at scale.  
The solution transforms raw transactional data into **actionable business insights** that support **customer retention, risk management, and revenue optimization**.

The dashboards are fully **interactive**, allowing stakeholders to drill down by **risk level, RFM segment, age group, gender, transaction time, and geography**.

---

## 🎯 Business Objectives
- Identify **high-value customers** and key revenue drivers  
- Detect **high-risk customers** contributing significant monetary value  
- Segment customers using **RFM (Recency, Frequency, Monetary) analysis**  
- Understand **customer behavior and transaction patterns**  
- Analyze **demographic distribution** to support targeted strategies  

---

## 📊 Dashboard Breakdown & Key Insights

---

## 1️⃣ Profitability and Risk Indicators

### Key KPIs
- **Total Monetary Value:** ₹1.47 Billion  
- **Average Credit Score:** 154.92  
- **High Risk Customers:** 634K  
- **Medium Risk Customers:** 118K  
- **Low Risk Customers:** 83K  

### Insights
- **High-risk customers form the largest segment**, indicating elevated exposure  
- Medium-risk customers maintain the **highest average account balance**  
- Champions and Loyal customers exhibit **higher credit scores and lower risk**
- Identification of **top high-revenue customers with high risk**, enabling early intervention

### Visuals Included
- Average Account Balance by Risk Level  
- Customer Distribution by Risk Level (Donut Chart)  
- Average Credit Score by RFM Segment  
- Customer-level table with monetary value and risk classification  

📷 Dashboard Preview  
![Profitability and Risk Indicators](images/profitability_risk.png)

---

## 2️⃣ Customer Segmentation Analysis (RFM)

### Key KPIs
- **Monetary Value from New Customers:** ₹178.90M  
- **Loyal Customers:** 27K  
- **New Customers:** 126K  
- **Customers Lost:** 131K  
- **Average Monetary per Customer:** ₹1.96K  

### Insights
- **Champions segment** delivers the highest revenue and engagement  
- **At-Risk customers** represent a large portion of the base with declining activity  
- **New customers** show moderate spend but strong growth potential  
- **Lost customers** contribute minimal revenue, validating churn patterns  

### Visuals Included
- Average Monetary Value per Customer by RFM Segment  
- Customer Distribution across RFM Segments  
- Total Revenue by RFM Segment  
- Frequency Score Analysis by RFM Segment  
- Most common age group across segments (30–45)

📷 Dashboard Preview  
![Customer Segmentation Analysis](images/customer_segmentation.png)

---

## 3️⃣ Customer Behaviour Insights

### Key KPIs
- **Maximum Transaction Amount:** ₹1.56M  
- **Average Account Balance:** ₹102.13K  
- **Total Transactions:** 1.04M  
- **Average Transaction Amount:** ₹1,566  

### Insights
- **Age group 30–45** contributes the highest transaction value  
- Transaction activity peaks during **weekday working hours**
- Clear **daily and weekly transaction trends** observed  
- Seasonal transaction fluctuations identified over time  

### Visuals Included
- Total Transaction Amount by Age Group  
- Transaction Amount Trend over Time  
- Transactions by Weekday and Transaction Hour  

📷 Dashboard Preview  
![Customer Behaviour Insights](images/customer_behaviour.png)

---

## 4️⃣ Customer Demographic Analysis

### Key KPIs
- **Total Customers:** 880K  
- **Male Customers:** 604K  
- **Female Customers:** 231K  
- **Average Customer Age:** 39.77 years  
- **Unique Locations:** 7.86K  

### Insights
- Customer base is **male-dominated (~72%)**
- Highest concentration of customers in **Mumbai, Bangalore, New Delhi, Gurgaon**
- Majority of customers fall within the **30–45 age group**
- High-value customers strongly correlate with urban locations

### Visuals Included
- Customers by Location and Gender  
- Gender Distribution  
- Customers by Age Group and Gender  
- Detailed customer-level demographic table  

📷 Dashboard Preview  
![Customer Demographic Analysis](images/customer_demographics.png)

---

## 🧹 Data Cleaning & Transformation

- Detected **inconsistent and invalid Date of Birth values** (future dates, extreme ages)  
  - These records had **negligible impact on analysis** and were removed
- Converted **Transaction Date and Transaction Time** from text format to proper **Date/Time data types**
- Removed duplicates and ensured **customer-level integrity**
- Created calculated fields for:
  - Age Groups
  - Risk Level Classification
  - RFM Scores
- Performed all transformations using **Power Query** and **DAX**

---

## 🧠 Analytical Techniques Used

- **RFM Segmentation (Recency, Frequency, Monetary)**
- **Risk Classification using Credit Score & Account Balance**
- **Time-Series Analysis**
- **Customer Cohort & Behavioral Analysis**
- **Descriptive and Comparative Analytics**

---

## 🛠️ Tools & Technologies

- **Power BI**
- **DAX (Data Analysis Expressions)**
- **Power Query (ETL)**
- **Data Modeling**
- **Interactive Dashboards & Slicers**

---

## 💼 Business Impact

- Enables early identification of **high-revenue, high-risk customers**
- Supports **targeted retention strategies** for Champions and Loyal customers
- Helps reduce exposure by prioritizing **risk mitigation actions**
- Improves marketing and operational decisions using **behavioral insights**

---

## 📂 Repository Structure

```text
📁 Bank-Customer-Analytics
│── 📁 images
│   ├── profitability_risk.png
│   ├── customer_segmentation.png
│   ├── customer_behaviour.png
│   └── customer_demographics.png
│── 📄 Bank_Customer_Analytics.pbix
│── 📄 README.md
```

📷 Dashboard Preview
<img width="1094" height="702" alt="Screenshot 2025-12-13 114118" src="https://github.com/user-attachments/assets/6b459712-208b-457c-854e-750f4ad92667" />
<img width="1097" height="707" alt="Screenshot 2025-12-13 032456" src="https://github.com/user-attachments/assets/c86c95cd-2f12-4c92-9ec9-8045720e6be6" />
<img width="1097" height="708" alt="Screenshot 2025-12-13 032408" src="https://github.com/user-attachments/assets/cfb5861f-dfa4-4cd6-b1dc-ce75ec6bcb8f" />
<img width="1099" height="708" alt="Screenshot 2025-12-13 025140" src="https://github.com/user-attachments/assets/39cf385c-2e42-4bcc-a5fb-fcb06db60761" />
<img width="1102" height="707" alt="Screenshot 2025-12-13 024525" src="https://github.com/user-attachments/assets/ec81a5bf-628d-431d-9375-b936efc7dd48" />


Screenshots of all dashboards are included in the repository.
