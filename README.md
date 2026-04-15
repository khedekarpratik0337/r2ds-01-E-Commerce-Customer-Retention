# R2DS #01 — RFM Customer Segmentation
### Requirement to Data Solution | E-Commerce | Customer Retention

---

## The Requirement

> *"We run flash sales every weekend but our repeat purchase rate is still dropping. I want to know which customers are worth targeting and which ones we're wasting budget on."*
> — Head of Growth

---

## Why This Matters

Acquiring a new customer costs 5x more than retaining one. If re-engagement campaigns are hitting the wrong people, you are burning budget and getting nothing back.

---

## Approach

**RFM Segmentation** — No ML needed.

Score every customer on three dimensions:

| Metric | What it Measures |
|--------|-----------------|
| Recency | How recently did they purchase? |
| Frequency | How often do they buy? |
| Monetary | How much do they spend? |

Customers are then grouped into segments:

| Segment | Description |
|---------|-------------|
| Champion | Bought recently, buys often, spends the most |
| Loyal Customer | Consistent buyers with decent spend |
| New Customer | Bought recently but low frequency |
| At Risk | Used to buy regularly but gone quiet |
| Needs Attention | Below average across all metrics |
| Lost | Haven't bought in a long time, low value |

---

## Deliverable

A report with clear action recommendations per segment — who to target, who to reward, and who to stop spending budget on.


## About This Series

This project is part of **R2DS: Requirement to Data Solution** — a LinkedIn series by DSBootcamp where we take real stakeholder requirements and solve them using data science skills.

Each post covers:
- A real business requirement
- Why it matters
- Data needed
- Features to build
- Approach (DS algorithm or simple analytics)
- Stakeholder deliverable
