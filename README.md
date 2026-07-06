# 🏥 Insurance Charges Analysis & Risk Segmentation

## 📌 Project Overview
This project analyzes the Medical Cost Personal Dataset to identify key drivers of insurance charges, segment customers by risk, and detect anomalies. 

The goal is to provide actionable insights for insurance companies to optimize pricing, target prevention programs, and manage risk.

This project demonstrates end-to-end skills in **Python, Tableau, and Data Storytelling** by transforming raw data into 5 business-focused visualizations.

---
## 🛠️ Skills Demonstrated
- **SQL**: Writing complex queries, aggregations, GROUP BY, and CTEs for business analysis
- **Data Analysis**: Data cleaning, feature engineering, statistical analysis
- **Data Visualization**: Creating 5 types of charts to tell a business story
- **Business Acumen**: Translating data into pricing and marketing strategy
- **Dashboarding**: Building interactive dashboards in Tableau

---

## 🎯 Business Questions
This project aims to answer the following questions:
1.  **What factors have the biggest impact on insurance charges?**
2.  **Are there any patterns in charges by region or demographic characteristics?**
3.  **Who are considered anomalies (outliers) in terms of insurance charges?**

---

## 📂 Dataset Information¶
Dataset
Health Insurance Claims

Source :
https://www.kaggle.com/datasets/yash9439/health-insurance-claims/code

Dataset Description¶
The dataset contains patient admission and operational information including:

| Column | Description |
| --- | --- |
| `age` | Age of the beneficiary |
| `sex` | Gender: male, female |
| `bmi` | Body Mass Index |
| `children` | Number of children/dependents |
| `smoker` | Smoking status: yes, no |
| `region` | Residential area: northeast, southeast, southwest, northwest |
| `charges` | Individual medical costs billed by health insurance |

**Data Quality**: No missing values.

---

## ⚙️ Tools & Technologies
- **SQL**: Data loading, data querying, filtering, and aggregation
- **Python**: Pandas, Numpy, Seaborn, Matplotlib for EDA and feature engineering
- **Tableau**: Interactive dashboard development
- **Google Colab**: Analysis documentation
- **Git & GitHub**: Version control and portfolio

---

## 🔄 Project Workflow
1.  **Data Loading**: Load `insurance.csv` into a SQL database for querying
2.  **SQL Analysis**: Use SQL to answer initial business questions: avg charges by group, count by region, outlier detection
3.  **Feature Engineering in Python**: Create `age_group`, `bmi_category`, and `risk_level`
4.  **Exploratory Data Analysis**: 5 visualizations in Python to validate SQL findings
5.  **Dashboard Development**: Build interactive dashboard in Tableau using the cleaned data
6.  **Conclusion & Recommendations**: Translate findings into business actions

---
# 📊 Dashboard Development

Build interactive dashboard in Tableau using the cleaned data
Tableau Public Dashboard :
👇
<div align="center">
  <iframe 
    src="https://public.tableau.com/views/InsuranceChargesAnalysisDashboard/InsuranceChargesAnalysisDashboard?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link" 
    width="1000" 
    height="800">
  </iframe>
</div>

[Open Dashboard in New Tab]([https://public.tableau.com/views/NamaDashboardKamu/Dashboard1](https://public.tableau.com/views/InsuranceChargesAnalysisDashboard/InsuranceChargesAnalysisDashboard?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))

---
# 💼 Business Analysis

## 🔍 Insights

### 1. Average Charges by Smoking Status
Smoking creates 2 distinct cost tiers. This is the single biggest factor.

### 2. Age vs Charges by Smoking Status
Age only impacts non-smokers. Smokers have high costs at all ages. Most outliers are smokers aged 40-60.

### 3. Risk Segmentation: Member Count vs Avg Charges
The "Very High Risk" segment is 5x more expensive than "Low Risk" despite having a similar member count.

### 4. Risk Segmentation: Age vs BMI
Two paths to high cost:
- Path 1: Young + Smoker + Obese.
- Path 2: Old + Obese + Non-Smoker.

### 5. Distribution of Charges by Region
- Southeast has the highest median and the most extreme outliers.
- Southwest is the most stable and affordable region.

---

## 🔑 Key Findings
1.  **Smoking is the #1 cost driver**  
    Smokers pay 4x more on average than non-smokers: `$32,050` vs `$8,434`.
2.  **Very High Risk profile identified**  
    Members aged 30-50 with BMI > 30 and Smoker status. This group has the highest charges and largest cost bubbles.
3.  **Southeast region is highest risk**  
    Southeast has the highest median charges and the most outliers above `$60,000`. Southwest is the lowest cost region.
4.  **BMI is a stronger predictor than Age**  
    Low Risk members exist even at age 60+ if BMI < 25. For non-smokers, charges increase with age. For smokers, charges are high at all ages.
5.  **Cost is driven by a small segment**  
    While "Low Risk" is the majority with 500+ members, the "Very High Risk" 20% of members drive disproportionately high costs.

---

## 💡 Business Recommendations
1.  **Tiered Pricing Strategy**  
    Increase premiums for smokers and individuals with BMI > 30. Offer discounts for wellness program participation.
2.  **Targeted Prevention Campaigns**  
    Focus smoking cessation and obesity programs on the Southeast region and the Age 30-50 demographic.
3.  **Fraud & Claim Review**  
    Flag all claims above `$50,000`, especially from the Southeast region, for manual review.
4.  **Product Development**  
    Create a "Low Risk Reward" program to retain the 500+ profitable, healthy members.

---

## ⚡ Skills Demonstrated
- **Data Analysis**: Data cleaning, feature engineering, statistical analysis
- **Data Visualization**: Creating 5 types of charts to tell a business story
- **Business Acumen**: Translating data into pricing and marketing strategy
- **Dashboarding**: Building interactive dashboards in Tableau
- **Communication**: Documenting insights clearly for stakeholders

---
## 📂 Repository
```text
Insurance-Charges-Analysis/
│
├── data/
│   └── insurance.csv
│
├── sql/
│   ├── q1_cost_by_age.csv
│   ├──q1_cost_by_bmi_category.csv
│   ├──q1_cost_by_smoker.csv
│   ├──q2_risk_segmentation_summary.csv
│   ├──q3_maxcharges_by_region.csv
│   └──q3_outliers.csv
│
├── notebooks/
│   └── Health_claim_EDA.ipynb
│
├── dashboard/
│   └── Insurance Charges Analysis Dashboard.twb
│
├── images/
│   ├── dashboard_preview.jpg
│   └── python_charts.jpg
│
├── README.md
└── LICENSE
```
