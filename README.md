# Mall Customer Segmentation

Unsupervised segmentation of retail customers with **K-Means**, turning raw demographic
and spending data into four named personas — each mapped to a concrete marketing play.

🔗 **Repo:** https://github.com/TrietCao/mall-customer-segmentation

## Problem
Mass marketing treats every shopper the same and wastes budget. The goal is to discover
natural customer groups from age, income and spending behaviour so campaigns can be targeted.

## Data
`Mall Customers.xlsx` — 200 customers, 7 attributes (no missing values, no duplicates).
- **Numeric:** Age · Annual Income (k$) · Spending Score (1–100)
- **Categorical:** Gender · Education · Marital Status

## Approach
1. Log-transform skewed numeric features
2. `StandardScaler` + one-hot encoding of categoricals
3. Choose K with the **elbow method** (`kneed`)
4. **K-Means** clustering
5. Project to 2-D with **PCA** and profile each cluster

## Results
The elbow method selected **K = 4**. K-Means produced four well-populated clusters
(sizes 64 / 58 / 40 / 38), interpreted as four actionable personas:

| Persona | Profile | Marketing play |
|---|---|---|
| Trend Spenders | Young · low income · high spend | Flash promos, trendy lines, social ads |
| VIP Loyalists | Middle-aged · high income · high spend | Membership perks, loyalty rewards |
| Careful Savers | Older · modest income · conservative | Value bundles, appreciation programs |
| Untapped Affluent | High income · low spend | Premium trials, personalized nudges |

A slide summary is in [`Mall_Customer_Segmentation.pptx`](Mall_Customer_Segmentation.pptx).

## Run it
```bash
pip install pandas numpy matplotlib seaborn scikit-learn kneed openpyxl
jupyter notebook "Mall Customers.ipynb"
```

## Stack
Python · pandas · scikit-learn (K-Means, PCA) · kneed · matplotlib / seaborn
