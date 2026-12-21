# Customer Intelligence System using RFM Analysis

## Project Overview

This project uses SQL-based RFM (Recency, Frequency, Monetary) analysis to group customers by purchasing behaviour and support targeted customer-retention decisions.

The SQL workflow calculates customer-level metrics, scores customers using five quantiles, and assigns six business segments: VIP, Loyal, At Risk, Lost, New, and Regular.

## Business Problem

Treating every customer identically makes it difficult to identify valuable customers, prioritize retention activity, and allocate marketing effort efficiently. RFM segmentation provides a structured way to distinguish customers by how recently and frequently they purchased and how much they spent.

## Project Objectives

- Identify high-value customers.
- Identify customers who may need retention or win-back activity.
- Classify customers into actionable segments.
- Support targeted marketing and customer-retention decisions.

## Dataset

- **Dataset:** Online Retail Dataset
- **Source:** UCI Machine Learning Repository
- **Working table used by the SQL script:** `chgpt`
- **Fields used:** `Invoice`, `CustomerID`, `InvoiceDate`, `Quantity`, `Price`, and `Country`.

The SQL script excludes rows with missing customer IDs, cancellation invoices (invoice numbers beginning with `C`), non-positive quantities, and non-positive prices from the RFM calculations. This keeps the scoring focused on identifiable customers and positive purchase transactions.

## RFM Method

| Metric | Definition | Calculation |
|---|---|---|
| Recency | How recently a customer purchased | Days between the dataset's latest valid purchase date and the customer's latest purchase date |
| Frequency | How often a customer purchased | Count of distinct invoice numbers |
| Monetary | How much a customer spent | Sum of quantity multiplied by price |

Each metric is divided into five relative groups using `NTILE(5)`. Higher recency scores represent more recent purchases; higher frequency and monetary scores represent greater purchase frequency and spend.

These are relative scores within this dataset, not fixed business thresholds. The segment labels are rule-based interpretations of those scores and should be reviewed against business context before campaigns are launched.

## Customer Segments

- **VIP:** Recent, frequent, high-spending customers.
- **Loyal:** Recent, frequent customers whose monetary score is below the VIP threshold.
- **At Risk:** Less-recent customers who previously had high frequency or monetary scores.
- **Lost:** Less-recent customers with low frequency and monetary scores.
- **New:** Very recent customers with the lowest frequency and monetary scores.
- **Regular:** Customers who do not meet the other segment rules.

## SQL Concepts Used

- Common Table Expressions (CTEs)
- Aggregate functions
- Window functions
- `NTILE(5)`
- `CASE WHEN`
- `CROSS JOIN`
- `DATEDIFF()`
- `GROUP BY`

## Project Workflow

```
Online Retail Dataset
        |
        v
Valid Purchase Rows
        |
        v
Customer Metrics
        |
        v
Reference Date and Recency
        |
        v
RFM Scores (five quantiles)
        |
        v
Rule-Based Customer Segments
        |
        v
Business Recommendations
```

## Business Actions

- VIP: Consider loyalty benefits and priority support.
- Loyal: Consider relevant cross-sell and upsell recommendations.
- At Risk: Prioritize retention outreach and investigate reasons for reduced activity.
- Lost: Test win-back campaigns where the economics justify the effort.
- New: Provide onboarding and relevant next-purchase recommendations.
- Regular: Continue appropriate lifecycle communication and monitor movement between segments.

These are proposed actions, not measured campaign outcomes. The project does not currently demonstrate uplift, retention improvement, or marketing ROI.

## Repository Structure

- `customer_intelligence_system.sql` — customer-level RFM output, segment-level summary (customer and revenue shares plus average metrics), and top-20 customer analysis.
- `Documentation/Business_Insights.md` — Segment-level business actions.
- `Dataset/dataset_info.md` — Dataset source and fields.
- `Screenshots/` — Reserved for query-output evidence; upload actual screenshots before presenting these as evidence.

## Future Improvements

- Run the segment summary and top-customer queries in MySQL, then record verified results and capture genuine query-output screenshots.
- Add Customer Lifetime Value (CLV) analysis.
- Build an interactive dashboard.
- Automate segmentation refresh and integrate with a CRM system.
