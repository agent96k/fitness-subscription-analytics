# FitnessHub Subscription Analytics

## Project Overview

FitnessHub is a subscription-based fitness platform offering personalized workout plans, nutrition coaching, and on-demand fitness classes. This project analyzes customer subscription behavior to understand retention, forecast future subscription revenue, and evaluate how quickly customer lifetime value recovers customer acquisition costs.

The analysis was completed in **Power BI** using customer and transaction data, with an interactive report consisting of three primary analyses:

- **Customer Cohort Analysis**
- **Revenue Forecast**
- **CAC vs. LTV Analysis**

## Executive Summary

The analysis identified a significant customer-retention challenge early in the subscription lifecycle. Customers typically cancel after approximately **three months**, with the largest decline in overall retention occurring between months 2 and 3.

Despite this early churn, subscription revenue is expected to continue growing. The 12-month forecast projects approximately **$2.68 million in subscription revenue** from February 2026 through January 2027.

Customer acquisition cost recovery differs substantially between cohorts. The **2024 cohort reached CAC break-even approximately 7 months after signup**, while the **2025 cohort had not recovered its acquisition cost within the 12 months observable in the dataset**.

---

## Customer Cohort Analysis

### Business Question
**After how many months do customers typically cancel their subscriptions?**

Customers typically cancel after approximately **three months**.

Overall customer retention declines from **71.6% in month 2 to 42.0% in month 3**, a **29.6 percentage-point decline** and the largest drop-off in the observed customer lifecycle.

After month 3, retention continues to decline, but at a more gradual rate. This indicates that the period before customers reach the end of their third subscription month represents a critical opportunity for retention efforts.

### Key Takeaway

FitnessHub should prioritize onboarding, engagement campaigns, and retention initiatives during the first three months of the customer lifecycle.

---

## Revenue Forecast

### Business Question
**What is the expected subscription revenue over the next 12 months, and does the forecast show evidence of seasonality?**

The 12-month forecast projects approximately **$2.68 million in subscription revenue** from February 2026 through January 2027.

Monthly subscription revenue is projected to increase from approximately **$178,000 in February 2026 to $259,000 in January 2027**, indicating continued revenue growth over the forecast period.

The forecasting tool was configured to look for a **12-month seasonal pattern**. However, the historical data does not show strong evidence of recurring seasonality. Instead, the dominant pattern in the available data is sustained subscription-revenue growth.

### Key Takeaway

Forecasted subscription revenue remains on an upward trajectory, though additional historical data would help determine whether a consistent annual seasonal pattern exists.

---

## CAC vs. LTV Analysis

### Business Question
**How long does it take for the 2024 and 2025 customer cohorts to recover their customer acquisition cost?**

### 2024 Cohort

The 2024 cohort reaches CAC break-even approximately **7 months after signup**.

At month 7:

- **Cumulative LTV:** $532,921
- **Total CAC:** $501,536.80

Month 7 is the first observed month in which cumulative LTV exceeds total customer acquisition cost.

### 2025 Cohort

The 2025 cohort **does not reach CAC break-even within the 12-month observation period**.

At month 12:

- **Cumulative LTV:** $1,063,636
- **Total CAC:** $1,162,459.11
- **Remaining CAC gap:** $98,823.11

This result should not be interpreted to mean that the 2025 cohort will never reach break-even. Rather, CAC had **not yet been fully recovered within the customer lifetime observable in the available dataset**.

### Key Takeaway

The 2024 cohort demonstrates successful CAC recovery within seven months. The 2025 cohort requires additional observation before its final CAC recovery period can be determined.

---

## Business Recommendations

Based on the analysis:

1. **Prioritize early customer retention.** The largest retention decline occurs around month 3, making the first three months the highest-priority period for engagement and retention initiatives.

2. **Continue monitoring revenue growth.** Subscription revenue is forecasted to generate approximately $2.68 million over the next 12 months, supporting a positive near-term revenue outlook.

3. **Monitor 2025 cohort profitability as additional data becomes available.** The cohort remains approximately $98,823 below CAC break-even at month 12.

4. **Evaluate CAC recovery by acquisition channel.** Comparing acquisition cost and customer lifetime value by channel could identify which marketing sources generate customers with the strongest long-term economics.

---

## Report Pages

The Power BI report contains three interactive pages:

### Customer Cohort
A monthly cohort retention matrix with conditional formatting used to identify customer drop-off throughout the subscription lifecycle.

### Revenue Forecast
A monthly subscription-revenue time series with a 12-month Power BI forecast and 95% confidence interval.

### CAC vs. LTV
An interactive comparison of cumulative customer lifetime value and customer acquisition cost for the 2024 and 2025 cohorts.

---

## Tools Used

- **Power BI Desktop**
- **Power Query**
- **DAX**
- **Microsoft Excel**
- **GitHub**

## Repository Structure

- `README.md` – Project overview and key findings
- `report.pbix` – Interactive Power BI report
- `data/Fitness_Subscriptions_Dataset.xlsx` – Source dataset
- `screenshots/cohort_analysis.png` – Customer cohort analysis
- `screenshots/revenue_forecast.png` – Revenue forecast
- `screenshots/cac_vs_ltv.png` – CAC vs. LTV analysis
- `screenshots/data_model.png` – Power BI data model
