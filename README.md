# FoodHub Order Analysis — EDA & Operational Intelligence
**MIT Professional Education | Foundations of Data Science Project**

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://python.org)
[![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas)](https://pandas.pydata.org)
[![seaborn](https://img.shields.io/badge/seaborn-Visualization-4C72B0)](https://seaborn.pydata.org)
[![MIT](https://img.shields.io/badge/MIT-Professional%20Education-A31F34)](https://professional.mit.edu)

---

## Project Overview

Full exploratory data analysis on **1,898 food delivery orders** across **1,200+ restaurants** for **FoodHub**, a NYC-based food aggregator platform. The analysis profiles order volume, cuisine demand, cost distribution, customer ratings, and delivery time variability — surfacing operational bottlenecks and revenue opportunities through structured EDA and business recommendations.

---

## Business Problem

FoodHub wants to analyze order data to understand demand patterns across restaurants and improve customer experience. As a data scientist, the task is to answer key business questions that will drive operational and marketing decisions.

**Key Questions Addressed:**
1. Which restaurants and cuisines drive the highest order volume?
2. What is the distribution of order costs and which orders qualify as high-value?
3. How do food preparation and delivery times vary, and where are the bottlenecks?
4. Which restaurants should receive promotional partnerships based on ratings and volume?
5. What are the root causes of high delivery times at specific restaurants?

---

## Dataset

| Property | Value |
|---|---|
| Total orders | 1,898 |
| Columns | 9 |
| Missing values | None explicit (736 unrated orders flagged) |
| Order cost range | $4.47 – $35.41 |
| Avg food prep time | 27.37 minutes |
| Avg delivery time | 24.16 minutes |

### Features
| Column | Description |
|---|---|
| `order_id` | Unique order identifier |
| `customer_id` | Customer identifier |
| `restaurant_name` | Restaurant name |
| `cuisine_type` | Type of cuisine ordered |
| `cost_of_the_order` | Order cost in USD |
| `day_of_the_week` | Weekday vs. Weekend |
| `rating` | Customer rating out of 5 (or 'Not given') |
| `food_preparation_time` | Minutes from order confirmation to pickup |
| `delivery_time` | Minutes from pickup to drop-off |

---

## Key Findings

### Demand & Revenue
- **Top cuisines by order volume:** American, Japanese, Italian, Chinese
- **Weekend orders** significantly outpace weekday orders — staffing and inventory should reflect this concentration
- **29.24% of orders exceed $20** — high-value segment worth targeted retention efforts
- **736 of 1,898 orders (38.8%) are unrated** — significant gap in customer satisfaction visibility

### Delivery Performance
- Average delivery time: **24.16 minutes** (std: 4.97 min)
- Average food prep time: **27.37 minutes** (consistent across cuisines)
- Top 10 highest-delivery-time restaurants average **30–33 minutes**
- **Key insight:** High-delay restaurants have very low order volumes (1–3 orders) — root cause is operational inefficiency, not demand overload

### Customer Satisfaction
- Most rated orders skew toward high ratings (4–5)
- Despite long delivery times, some restaurants (Carmine's, Haru Gramercy Park, Taro Sushi) maintain perfect 5.0 ratings — quality perception overrides wait time in these cases
- Sarabeth's West: long delivery + low rating (3.0) — signals broader service dissatisfaction

### Promotional Recommendations
Top candidates for promotional partnership (high ratings + high order volume):
- **Shake Shack**
- **The Meatball Shop**
- **Blue Ribbon Fried Chicken**
- **Blue Ribbon Sushi**

---

## Root Cause Analysis — Delivery Delays

| Cause | Probability | Detail |
|---|---|---|
| Operational inefficiencies / logistics | High | Low order volumes suggest internal process issues, not demand overload |
| Customer satisfaction discrepancy | Moderate | High-rated slow restaurants — customers tolerate waits for perceived quality |
| General service dissatisfaction | Lower | Specific cases (Sarabeth's West) combine slow delivery + low ratings |
| Cuisine-specific preparation | Lower | Prep time consistent across cuisines — not the universal driver |

---

## Operational Recommendations

| # | Recommendation | Expected Impact |
|---|---|---|
| 1 | Implement delivery route optimization and flexible driver allocation | ↓ Delivery time for high-delay restaurants |
| 2 | Provide process-improvement consultations to high-delay, low-volume restaurants | ↑ Kitchen efficiency, ↓ bottlenecks |
| 3 | Proactively communicate longer wait times + minor compensations for delays | ↑ Customer satisfaction scores |
| 4 | Implement targeted rating prompts and incentives at low-feedback restaurants | ↑ Rating coverage, ↓ data gaps |
| 5 | Prioritize Shake Shack, The Meatball Shop, Blue Ribbon for promotional campaigns | ↑ Revenue, ↑ brand association |

---

## Analysis Structure

```
EDA Pipeline:
├── Data Overview & Sanity Checks
│   ├── Shape, dtypes, missing values
│   └── Statistical summary
├── Univariate Analysis
│   ├── Rating distribution
│   ├── Cuisine type counts
│   ├── Cost distribution (histogram + boxplot)
│   ├── Prep time & delivery time distributions
│   └── Day of week patterns
├── Bivariate Analysis
│   ├── Cost vs. cuisine type
│   ├── Delivery time vs. day of week
│   ├── Rating vs. delivery time
│   └── Prep time vs. cuisine type
├── Multivariate Analysis
│   ├── Correlation heatmap
│   └── High-delivery restaurant deep-dive
└── Business Recommendations
```

---

## Project Structure

```
foodhub-order-analysis/
│
├── README.md
├── notebooks/
│   └── FoodHub_Order_Analysis.ipynb           # Full EDA notebook
├── data/
│   └── foodhub_order.csv                      # Dataset (add your own copy)
├── images/
│   └── cuisine_distribution.png
│   └── delivery_time_analysis.png
│   └── cost_distribution.png
│   └── correlation_heatmap.png
└── requirements.txt
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
scipy
```

Install with:
```bash
pip install -r requirements.txt
```

---

*MIT Professional Education — Professional Certificate in Data Science & AI*
*Author: Vaibhav Khalas | Johns Hopkins Medicine*
