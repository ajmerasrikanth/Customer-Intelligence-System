# Customer Intelligence System using RFM Analysis

## Project Overview

This project builds a Customer Intelligence System using RFM (Recency, Frequency, Monetary) Analysis to classify customers into meaningful business segments.

The system identifies customers as VIP, Loyal, At Risk, Lost, New, and Regular, making customer behavior easier for business teams to understand.

The primary objective of this project is to help the marketing team identify high-value customers, prioritize customer retention efforts, and design targeted marketing campaigns.

By segmenting customers based on purchasing behavior, the business can invest its marketing budget more effectively, improve customer retention, and achieve a higher return on investment (ROI).

---

## Business Problem

Marketing teams often treat all customers the same despite significant differences in purchasing behavior.

Without customer segmentation, it becomes difficult to identify high-value customers, detect customers at risk of churn, and prioritize marketing efforts effectively.

As a result, marketing campaigns become less personalized, customer retention decreases, and marketing budgets may be spent on the wrong customers, reducing overall marketing ROI.

---

## Project Objectives

- Identify high-value customers.
- Classify customers into meaningful business segments.
- Support targeted marketing campaigns.
- Improve customer retention.
- Enable data-driven business decisions.
- Increase marketing ROI.

---

## Dataset

**Dataset:** Online Retail Dataset

**Columns Used**

- Invoice
- CustomerID
- InvoiceDate
- Quantity
- Price
- Country

---

## SQL Concepts Used

- Common Table Expressions (CTEs)
- Aggregate Functions
- Window Functions
- NTILE()
- CASE WHEN
- CROSS JOIN
- DATEDIFF()
- GROUP BY
- ORDER BY

## Project Architecture

```
Online Retail Dataset
        │
        ▼
Customer Metrics
        │
        ▼
Reference Date
        │
        ▼
Base RFM
        │
        ▼
RFM Score
        │
        ▼
Customer Segments
        │
        ▼
Business Insights
```




## Customer Segments

- VIP
- Loyal
- At Risk
- Lost
- New
- Regular

---

## Business Value

This project enables the marketing team to:

- Identify valuable customers.
- Detect customers at risk.
- Improve customer retention.
- Allocate marketing budget effectively.
- Increase ROI through targeted campaigns.

---

## Future Improvements

- Add Customer Lifetime Value (CLV)
- Build an interactive Power BI Dashboard
- Automate the segmentation process
- Schedule automatic data refresh
- Integrate with CRM systems