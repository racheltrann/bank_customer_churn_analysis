# Bank Customer Churn Analysis

**[🔗 View the interactive dashboard](https://app.powerbi.com/view?r=eyJrIjoiMzIxN2I3ZGEtMjM1Yy00ZjhmLTkwNTUtMjMxYWQwNzM3MzJlIiwidCI6IjhhMTk4ODczLTRmZWMtNGU3Ni04MTgyLWNhNDc5ZWRiYmQ2MCIsImMiOjZ9)**

## Project Background

Customer retention is a core business priority for financial institutions. When clients close their accounts, the bank loses recurring revenue, weakens its market position, and incurs higher costs — acquiring a new customer costs five to seven times more than retaining an existing one.

In this project, I conducted an end-to-end analysis using a bank customer dataset from Kaggle to identify the primary drivers of customer attrition. My objectives were to uncover behavioral patterns behind churn, identify high-risk customer segments, and deliver actionable recommendations to improve retention.

**Tools:** Power BI

## Dataset Overview

I evaluated 10,000 customer profiles across the following variables:

- **Client Attributes:** `CustomerId`, `Surname`, `Geography`, `Gender`, `Age`
- **Financial Profile:** `CreditScore`, `Balance`, `EstimatedSalary`
- **Account Engagement:** `Tenure`, `NumOfProducts`, `HasCrCard`, `IsActiveMember`
- **Target Metric:** `Exited` (1 = left the bank, 0 = retained)

## Data Cleaning & Model Preparation

I used Power BI as my primary tool for data preparation, exploration, and visualization. After importing the CSV into Power Query, I verified all field data types and confirmed there were zero missing values or duplicate customer entries.

I intentionally excluded `CustomerId` and `Surname` from analytical measures — they're unique identifiers with no predictive signal — and removed `Geography` (Germany, France, Spain) to focus specifically on age, gender, and core financial drivers.

## Key Business Questions

1. What main factors drive customers to leave the bank?
2. Which customer segments (by age and gender) have the highest churn rate?
3. When in the customer journey does churn risk peak?
4. How do account activity, product count, and credit card ownership impact churn?
5. What specific actions can the bank take to keep high-risk customers?

## Dashboard Overview

![Bank Customer Churn Dashboard](images/dashboard-overview.png)

## Key Findings

### Overall Churn Rate
The bank's total customer base stands at **10,000 members**, with **5,000 active members** and **2,037 total exited customers**, yielding an overall churn rate of **20.4%**.

### Primary Driver: Activity Status
Activity status is the strongest behavioral predictor of churn. Before customers officially close their accounts, they gradually stop using the mobile app, making transactions, or paying with their cards.

| Status | Total | Exited | Churn Rate |
|---|---|---|---|
| Active | 5,151 | 735 | 14.3% |
| Inactive | 4,849 | 1,302 | 26.9% |

**48.5%** of the customer base is currently inactive. These disengaged members churn at **26.9%**, compared to just **14.3%** for active members — **inactive customers are 1.9x more likely to leave.**

### Gender Differences

| Gender | Total | Exited | Churn Rate |
|---|---|---|---|
| Female | 4,543 | 1,139 | 25.1% |
| Male | 5,457 | 898 | 16.5% |

Female clients are **1.5x more likely** to exit than male clients. **Inactive females represent the single highest-risk demographic in the entire portfolio**, reaching a **32.1% churn rate** — nearly 1 in 3 disengaged women eventually leaves the bank.

Even when fully engaged, active females experience an **18.1% churn rate** — notably higher than the *overall* churn rate for male customers (16.5%), pointing to underlying product or service mismatches for women.

Transitioning from active to inactive roughly **doubles** churn risk regardless of gender (1.8x for females, 2.0x for males).

### Age Group

The bank's customer volume is concentrated in younger demographics (**ages 30-40**, peaking at **2,308 customers**), where churn remains very low (8%-13%). But churn risk sharply increases with age:

- **Ages 50-59** have the highest churn rate across all clients: **56.04%**
- **Inactive customers aged 60-69** experience an extreme churn rate exceeding **90%**

Older customers typically hold higher account balances and lifetime value, so losing this segment represents a significantly larger financial loss than the raw churn percentage suggests.

### Financial Factors (Salary, Balance, Credit Score)

| Gender | Status | Avg. Salary | Avg. Balance | Avg. Credit Score |
|---|---|---|---|---|
| Female | Exited | $102,949 | $89,037 | 647 |
| Female | Retained | $99,816 | $71,183 | 652 |
| Male | Exited | $99,584 | $93,736 | 643 |
| Male | Retained | $99,680 | $73,912 | 652 |

Customers who exit hold **substantially higher average balances** than those who stay. But average salary (~$100K) and credit scores (~650) are nearly identical across both groups — **churn is not triggered by financial distress, job loss, or poor credit standing.**

Since exited clients are high-income, high-balance individuals with solid credit, their departure points to **rate sensitivity** (seeking higher yields elsewhere) or **poor premium-relationship management**, not basic banking needs.

### Customer Tenure
Average tenure is ~5 years across all age groups and is relatively evenly distributed — it does not meaningfully differentiate churn behavior compared to activity status, age, and gender.

### Customer Engagement by Product Count
Average products per customer sits between 1.43-1.56, indicating low cross-sell depth across the portfolio. Exited clients show lower product engagement (1.43-1.51) than retained clients (1.54-1.56) — customers with fewer products are less "anchored" to the bank.

## High-Risk Customer Segmentation

**1. Inactive Clients Aged 60-69** — the single highest churn risk in the portfolio (90%+). A smaller total customer count, but losing nearly every customer in this demographic erodes the bank's high-value wealth management and retirement deposit base.

**2. Overall Clients Aged 50-59** — an extreme 56.04% churn rate, meaning more than half of all clients in this age group eventually exit regardless of activity status. These are high-lifetime-earning individuals with higher-than-average balances; departures are driven by rate sensitivity and premium-service expectations, not financial distress.

**3. Inactive Female Customers** — a 32.1% churn rate, reflecting clear product mismatches, ineffective cross-selling, and a lack of tailored engagement strategy for women.

## Recommendations

- **For senior account holders (50+):** transition from transactional service to high-touch relationship management — automatically waive monthly maintenance fees at balance thresholds, offer fee-free checkbooks/wire transfers, and introduce yield-competitive deposit products to prevent high-balance capital from flowing to competitors.
- **For inactive female clients:** implement automated early-warning triggers that deploy tailored promotional offers or cashback rewards when account activity drops over a 60-day window, alongside reviewing product structures to better align with female spending preferences.
- **Across all segments:** treat inactive status as the primary early-warning signal before a customer exits. Offer multi-product bundles and digital activity incentives to increase the average product count beyond the current ~1.5 per customer.

## What I Learned

Turning a raw dataset into a clean, compelling story required staying intentional at every step. In Power Query, I cleaned missing/broken text entries, fixed data types, and renamed columns so the dataset would process smoothly.

To improve dashboard readability, I converted binary flags (0/1) into clear status labels ("Exited," "Retained," "Active," "Inactive"). I also found Power BI's default 10-year age grouping too broad, so I built custom 5-year age buckets — which surfaced precise churn trends hiding within smaller age groups.

In DAX, I used `COUNT` for total customers, `DIVIDE` for churn rate, and conditional logic to reclassify member statuses — organizing all custom measures into a dedicated metrics table for easy auditing.

Finally, effective communication came down to clarity: choosing the right visual for each data type (line charts for trends, column charts for categorical comparisons), removing clutter like redundant axis labels, and using concise titles/conditional formatting to highlight key takeaways directly.

## Dataset

Source: [Banking Churn Analysis & Modeling](https://www.kaggle.com/code/kdsharma/banking-churn-analysis-modeling)

## Notes

The dashboard link above is published via Power BI's "Publish to web" feature and requires no login. A static screenshot is also included in `images/` as a fallback in case the link is ever revoked or expires.
