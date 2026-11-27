# Project -- Business Questions, Findings & Recommendations

## Interview Quick Notes

**Project:** Customer Behavior & Revenue Analytics

**Dashboard date filter:** 1 January 2023 to 31 December 2025, where the
date slicer is available. The RFM page is a full-history snapshot.

### 1. Which customers drive revenue and what does overall performance look like?

**Finding:**

-   Total Revenue was **₹704.06M**.
-   Total Orders were **10,000**.
-   The overview showed approximately **2K customers**. The RFM segment
    counts add up to **1,993 customers**.
-   Average Order Value (AOV) was **₹70.41K**.
-   Revenue per Customer was **₹353.27K**.
-   Repeat Customer Rate was **96.04%**.
-   South generated the highest total regional revenue at **₹269M**,
    followed by West at **₹229M**, North at **₹189M** and Central at
    **₹17M**.
-   The revenue and active-customer charts show a sharp increase around
    January 2025.

**Recommendation:**

Monitor revenue, active customers and repeat customer behavior every
month. Investigate the sharp January 2025 increase before treating it as
normal business growth. Compare regional revenue with revenue per
customer, not total revenue alone.

### 2. Which customer segments contribute the most revenue?

**Finding:**

  Customer Segment     Customers    Revenue
  ------------------ ----------- ----------
  Loyal                      601   ₹207.01M
  Champions                  297   ₹196.76M
  Regular                    660   ₹137.93M
  At Risk                    297   ₹133.58M
  New / Promising            138    ₹28.78M

-   The top 20% of customers generated **45.53% of total revenue**.
-   At-Risk customers were associated with **₹133.58M** in historical
    revenue, around **19% of total revenue**.
-   Champions and Loyal customers together generated **₹403.77M**,
    around **57.35% of total revenue**.

**Recommendation:**

Protect Champions and Loyal customers through consistent service and
relevant loyalty benefits. Prioritize high-value At-Risk customers for
re-engagement, starting with customers who previously generated more
revenue. Treat the ₹133.58M as historical revenue associated with the
segment, not guaranteed recoverable revenue.

### 3. Are customers returning, and are they being retained?

**Finding:**

-   Repeat Customer Rate was **96.04%**.
-   Purchase Frequency was **5.02 orders per customer**.
-   Churn Rate was **74.71%**, using the project's rule of more than 90
    days since the last purchase.
-   The regional churn chart shows **550** churned customers in South,
    **490** in West, **415** in North and **34** in Central. These
    values total **1,489**. The KPI card displays this as `1K` because
    of its display units.
-   The monthly retention trend is visibly higher during 2025, mostly
    around 20%--30%, with a peak close to 34% in January 2025.
-   The overall Retention Rate, Returning Customer and Retained Customer
    cards currently show `--`, so a single overall retention rate cannot
    be reported from this dashboard screenshot.

**Recommendation:**

Fix the three blank retention-related cards and validate their date
context. Continue monitoring monthly retention and churn separately. Use
the 90-day rule consistently, and prioritize re-engagement for inactive
customers with higher historical value. Do not treat the 96.04% repeat
customer rate as the retention rate.

### 4. What product, return and regional patterns can guide business actions?

**Finding:**

-   Laptops generated the highest category revenue across the customer
    segments. Smartphones and Electronics were the next largest
    categories.
-   Loyal and Champions customers contributed strongly to revenue in the
    major categories.
-   Customer Value by Region was highest in Central at **₹370K**,
    followed by South at **₹366K**, West at **₹346K** and North at
    **₹343K**.
-   South had the highest total regional revenue (**₹269M**), while
    Central had the highest revenue per customer despite having the
    lowest total regional revenue.
-   Overall Return Rate was **0.48%**.
-   Return Rate by segment ranged from **0.42% to 0.58%**. Regular
    customers had the highest rate at 0.58%, while Loyal customers had
    the lowest at 0.42%. The difference is small.

**Recommendation:**

Use category revenue patterns to plan relevant segment-based offers,
then test the offers before scaling them. Review Central's customer base
alongside its high revenue per customer and low total revenue. Monitor
return rates, but do not treat the small differences between segments as
a major problem without further evidence.

------------------------------------------------------------------------

## Overall Conclusion

The analysis showed that revenue is led by Loyal and Champions
customers, while a meaningful amount of historical revenue is associated
with the At-Risk segment. The top 20% of customers generated 45.53% of
revenue. The dashboard also showed a 74.71% churn rate under the
project's 90-day inactivity rule and a 96.04% repeat customer rate.

Category and regional analysis provided additional direction for
customer engagement. However, the blank retention KPI cards and the
`Returned/Customer` card need to be checked before those measures are
used for business decisions.

## Final Business Recommendation

Prioritize high-value At-Risk customers for re-engagement, protect
Champions and Loyal customers, monitor repeat purchases and churn
monthly, and use category and regional revenue patterns to guide
targeted offers. First, fix the blank retention cards and validate the
`Returned/Customer` measure so the dashboard reports reliable KPIs.

------------------------------------------------------------------------

## Short Interview Answer

"I built a Customer Behavior and Revenue Analytics project using MySQL
and Power BI. I used SQL to perform eight business analyses, including
RFM segmentation, revenue concentration, new versus returning customers,
retention, churn, purchase frequency and customer drivers.

I then created a four-page Power BI dashboard covering Executive
Overview, Customer Segmentation and Values, Retention and Churn, and
Customer Drivers and RCA.

The analysis showed that the top 20% of customers generated 45.53% of
revenue, and 297 At-Risk customers were associated with ₹133.58M in
historical revenue. My recommendation was to prioritize valuable At-Risk
customers for re-engagement, protect Champions and Loyal customers, and
monitor customer retention and churn regularly."

------------------------------------------------------------------------

## Important Interpretation Notes

-   At-Risk RFM customers are not automatically the same as churned
    customers.
-   At-Risk Revenue is historical revenue, not guaranteed recoverable
    revenue.
-   Repeat Customer Rate and Retention Rate are different measures.
-   The overall Retention Rate card is blank in the current dashboard
    screenshot.
-   Category revenue by segment does not prove customer preference or
    causation.
-   Churned customer counts by region should be compared with each
    region's customer base before comparing churn risk.
