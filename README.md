# MySQL-Module-End-Assignment
Final Assessment
## Dataset
- **Database:** ecomm
- **Main Table:** customer_churn
- **Rows:** 5655 customers
- **Columns:** CustomerID, ChurnStatus, Tenure, CityTier, PreferredPaymentMode, etc.

##  Key Analysis Done

### 1. Data Cleaning
- Renamed `Churn` to `ChurnStatus` (Churned / Active)
- Renamed `Complain` to `ComplaintReceived`

### 2. Data Exploration
- Count of Churned vs Active customers
- Average Tenure & Total Cashback of Churned customers
- Percentage of Churned customers who complained
- City Tier with highest churn for Laptop & Accessory
- Most preferred payment mode among Active customers
- Total order amount hike for Single + Mobile Phone users
- Average devices for UPI users
- Gender with highest coupons used
- Top 3 Order Categories with highest average cashback
- Distance categorization using CASE WHEN (Very Close / Close / Moderate / Far)
- Customers who are Married, Tier-1, and Orders > Average
