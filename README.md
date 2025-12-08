# SaaS Customer & Revenue Analytics Dashboard

> End-to-end Power BI dashboard analyzing customer behavior, revenue trends, and product engagement for a B2B SaaS company

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Formulas-orange)](https://dax.guide/)


## Business Context

A B2B SaaS company launched in early 2023 with three subscription tiers (Basic, Pro, Enterprise) and is experiencing steady growth. However, leadership lacks unified visibility into the key metrics that drive sustainable growth: user engagement, churn patterns, revenue distribution, and customer satisfaction.

**The Challenge:**  
Without clear analytics connecting user behavior to revenue outcomes, the company struggles to answer critical questions like "Why are customers churning?", "Which features drive retention?", and "Where should we invest product resources?"

**The Ask:**  
Build a comprehensive analytics dashboard that tracks active users, churn trends, MRR by plan tier, feature adoption rates, and customer satisfaction—enabling data-driven decisions across Product, Customer Success, and Executive teams.

---

## Solution Overview

An interactive Power BI dashboard that consolidates customer, subscription, usage, and support data into a single source of truth. The dashboard provides actionable insights across four key dimensions:

**1. Revenue Health**
- Monthly Recurring Revenue (MRR) tracking by plan tier
- Revenue growth trends and plan distribution
- Identifies which tiers drive the most value

**2. Customer Retention**
- Active vs. churned customer tracking (month-over-month)
- Churn rate trends with root cause analysis
- Churn event breakdown by reason and timing

**3. Product Engagement**
- Feature usage intensity across Basic, Pro, and Enterprise plans
- Adoption rates for core features
- Correlation between feature usage and churn/upgrades

**4. Customer Health**
- Net Promoter Score (NPS) based on satisfaction ratings (1-5 scale)
- Support ticket volume and resolution patterns
- At-risk customer identification through support + usage data

---

## Data Architecture

**Five normalized tables in a star schema:**

| Table | Description | Key Fields |
|-------|-------------|------------|
| **Customers** | Customer profiles and account details | CustomerID, SignupDate, Country, PricingPlan |
| **Subscriptions** | Subscription lifecycle and revenue | SubscriptionID, StartDate, EndDate, MRR, ChurnFlag |
| **FeatureUsage** | Product interaction logs | CustomerID, FeatureName, UsageCount, Date |
| **SupportTickets** | Customer support interactions | TicketID, CustomerID, Priority, SatisfactionScore, ResolvedFlag |
| **ChurnEvents** | Churn attribution and financial impact | CustomerID, ChurnDate, ChurnReason, RefundAmount |

**Data Model Benefits:**
- Enables drill-through analysis from high-level KPIs to individual customer records
- Supports time-based comparisons with proper date table relationships
- Allows segmentation by plan tier, country, cohort, and behavior

---

## Key Insights & Metrics

### Primary KPIs (Month-over-Month)
- **Active Customers**: Total customers with active subscriptions
- **Churned Customers**: Cancellations in the current period
- **Monthly Recurring Revenue (MRR)**: Predictable monthly revenue by plan
- **Net Promoter Score (NPS)**: Customer satisfaction index (normalized from 1-5 scale)
- **Feature Usage Intensity**: Normalized engagement score across all features

### Strategic Findings

**Revenue Concentration**
- Track which pricing tiers contribute most to MRR
- Identify opportunities for upselling underutilized accounts
- Monitor revenue risk from churn in high-value segments

**Churn Root Causes**
- Quantify churn reasons: pricing, product gaps, support issues, competition
- Correlate churn timing with onboarding milestones
- Identify patterns in customers who churn vs. those who stay

**Feature Adoption Patterns**
- Measure which features drive stickiness and reduce churn
- Identify underutilized features by plan tier
- Highlight feature gaps that lead to downgrades or cancellations

**Support as a Leading Indicator**
- Low satisfaction scores (NPS <3) precede churn by 2-4 weeks
- High ticket volume correlates with at-risk accounts
- Resolution speed impacts retention rates

---

## Dashboard Views

### 1. Executive Summary
- High-level KPIs with trend indicators
- MRR by plan tier (stacked area chart)
- Active vs. churned customers (line chart)
- NPS score distribution

### 2. Churn Analysis
- Month-over-month churn rate trends
- Churn reason breakdown (bar chart)
- Time-to-churn analysis (cohort view)
- Revenue lost to churn

### 3. Product Engagement
- Feature usage heatmap by plan tier
- Most/least adopted features
- Usage intensity vs. churn correlation
- User onboarding funnel

### 4. Customer Health
- Support ticket trends
- NPS by customer segment
- At-risk customer table (low usage + low satisfaction + high tickets)
- Customer satisfaction distribution

---

## Technical Implementation

**Built With:**
- Power BI Desktop (visualization and interactive reporting)
- DAX (calculated measures, time intelligence, KPIs)
- Power Query (data transformation and modeling)

**Key DAX Measures:**

```dax
Active Customers = 
CALCULATE(
    DISTINCTCOUNT(Subscriptions[CustomerID]),
    Subscriptions[ChurnFlag] = FALSE()
)

MRR = 
SUM(Subscriptions[MRR])

Churn Rate = 
DIVIDE(
    [Churned Customers],
    [Active Customers Previous Month],
    0
)

NPS = 
AVERAGE(SupportTickets[SatisfactionScore]) * 20 - 100
// Converts 1-5 scale to -100 to +100 NPS range
```

**Data Modeling:**
- Star schema with fact tables (Subscriptions, FeatureUsage, SupportTickets, ChurnEvents)
- Dimension table (Customers)
- Date table with fiscal calendar for time intelligence
- Bi-directional filtering enabled for drill-through analysis

---

## Business Impact

This dashboard enables:

**For Product Teams:**
- Prioritize feature development based on adoption and impact on retention
- Identify onboarding friction points through usage patterns
- Validate feature effectiveness post-launch

**For Customer Success:**
- Proactively identify at-risk accounts before they churn
- Prioritize outreach based on health scores (usage + satisfaction + support)
- Track effectiveness of retention campaigns

**For Leadership:**
- Monitor revenue health across plan tiers
- Understand true drivers of churn vs. growth
- Make informed decisions on pricing, packaging, and roadmap

---

## Project Structure

```
├── README.md
├── dashboard/
│   └── SaaS_Overview_Dashboard.pbix
├── data/
│   ├── customers.csv
│   ├── subscriptions.csv
│   ├── feature_usage.csv
│   ├── support_tickets.csv
│   └── churn_events.csv
├── documentation/
│   ├── data_dictionary.md
│   └── metrics_definitions.md
└── screenshots/
    ├── executive_summary.png
    ├── churn_analysis.png
    ├── product_engagement.png
    └── customer_health.png
```

---

## How to Use

1. Download the `.pbix` file from the `dashboard/` folder
2. Open in Power BI Desktop
3. (Optional) Replace fictional data with your own following the schema in `data_dictionary.md`
4. Use slicers to filter by date range, plan tier, country, or customer segment
5. Click on visuals to drill through to customer-level details

---

## Future Enhancements

- [ ] Predictive churn model using customer behavior scores
- [ ] Cohort retention analysis (monthly/quarterly)
- [ ] Revenue expansion tracking (upsells and cross-sells)
- [ ] Integration with CRM data for sales pipeline visibility
- [ ] Automated email alerts for at-risk accounts
- [ ] Customer lifetime value (LTV) calculations

---

## Author

**Ayomide Gafar**  
Data Analyst | SaaS Analytics  
📧 ayomidegafar79@gmail.com  
🐦 [@Suavetheprodigy](https://twitter.com/Suavetheprodigy)  


---

## License

This project uses fictional data for portfolio demonstration purposes.

---

*Building analytics solutions that help SaaS companies understand their customers, reduce churn, and grow sustainably.*
