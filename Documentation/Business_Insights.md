# Business Insights and Segment Actions

The following are proposed actions based on the segment definitions in the SQL script. They are recommendations, not evidence that a campaign has already improved retention or revenue.

| Segment | Behaviour represented by the SQL rules | Suggested business action |
|---|---|---|
| VIP | High recency, frequency, and monetary scores | Consider exclusive loyalty benefits, priority support, and relevant product recommendations. |
| Loyal | High recency and frequency, with a lower monetary score than VIP | Test cross-sell and upsell recommendations that fit prior purchases. |
| At Risk | Low recency score with a high frequency or monetary score | Prioritize retention outreach; investigate the customer's previous value and time since last purchase. |
| Lost | Low recency, frequency, and monetary scores | Consider a targeted win-back test, subject to expected campaign economics. |
| New | High recency with the lowest frequency and monetary scores | Provide onboarding and relevant next-purchase recommendations. |
| Regular | Does not meet the other segment rules | Continue suitable lifecycle communication and monitor changes in behaviour. |

## Interpretation cautions

- RFM scores are relative quintiles calculated within the analyzed dataset using `NTILE(5)`; they are not fixed monetary or time thresholds.
- The labels depend on the CASE rules in `customer_intelligence_system.sql`. They should be validated with segment counts and sample customers before operational use.
- A low-recency score means a longer time since the latest purchase relative to other customers in this dataset; it does not by itself prove that a customer has churned.
- The current analysis does not measure campaign effectiveness, incremental revenue, customer lifetime value, or marketing ROI.

## Metrics to validate after running the SQL

The SQL script now includes a segment-level summary with:

- Customer count and percentage by segment.
- Segment monetary total and percentage of total monetary value.
- Average purchase frequency and average recency in days.

It also includes a top-20 customer query ranked by monetary value. These outputs should be run against the working MySQL table `chgpt` before adding numerical claims or business conclusions to this document.

**Metric definition:** monetary value is calculated as `SUM(quantity * price)` from valid, positive, non-cancelled item rows. It is not the same as payment value and does not include shipping charges.
