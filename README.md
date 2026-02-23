# E-Commerce Customer Segmentation


## Overview

This project implements an end-to-end customer segmentation pipeline on a real-world e-commerce dataset. Instead of treating all customers the same, the goal is to **discover distinct behavioral groups** — from loyal high-spenders to churned one-time buyers — and prescribe targeted marketing strategies for each.

The pipeline covers everything from raw data cleaning to trained model serialization, using the industry-standard **RFM framework** as the feature foundation and comparing **K-Means** vs **Gaussian Mixture Model (GMM)** clustering.

---

##  Methodology

### 1 · Data Cleaning

The raw dataset required several cleaning steps before any analysis:

| Issue | Action |
|---|---|
| Missing `CustomerID` | Dropped — required for customer-level analysis |
| `UnitPrice == 0` | Dropped — likely promotions or data errors |
| Negative `Quantity` (prefix `C` in `InvoiceNo`) | Dropped — confirmed cancellations |

### 2 · Feature Engineering (RFM + Behavioral Metrics)

Transactions were aggregated at the **customer level** to produce six features:

| Feature | Description |
|---|---|
| **Recency** | Days since the customer's last purchase |
| **Frequency** | Number of unique invoices |
| **Monetary** | Total spending (`UnitPrice × Quantity`) |
| **AverageOrderValue** | `Monetary / Frequency` |
| **ProductDiversity** | Number of unique `StockCode`s purchased |
| **PurchaseSpan** | Days between first and last purchase |

### 3 · Preprocessing

Most features were **right-skewed with outliers**. Outliers were preserved (they represent high-value customers) and skewness was addressed with:

- **`np.log1p` transformation** on Recency, Frequency, Monetary, AverageOrderValue, ProductDiversity
- **`StandardScaler`** applied to all features to ensure equal weighting during clustering

### 4 · Clustering

Two algorithms were compared:

**K-Means (k=4)** — Optimal `k` selected via Elbow method + Silhouette scores.

**Gaussian Mixture Model (k=5)** — Optimal components selected via BIC score. Chosen as the final model because it produced **more nuanced, probabilistic, and actionable segments** compared to K-Means.

---

## Customer Segments (GMM Results)

| Segment | Recency | Frequency | Monetary | Verdict |
|---|---|---|---|---|
| 👑 **VIPs** | ~21 days | ~16× | $9,069 | Most valuable — highly engaged, bulk of revenue |
| ⭐ **Loyalists** | ~44 days | ~5× | $1,947 | Active & consistent — future VIPs |
| 🛒 **Regular Customers** | ~70 days | ~3× | $1,286 | Average engagement — room to grow |
| ⚠️ **At-Risk** | ~94 days | ~2× | $887 | Showing churn signals — need reactivation |
| 💤 **Lost** | ~156 days | 1× | $412 | Bought once, inactive — low priority |

---

##  Marketing Strategies

<details>
<summary><b>👑 VIPs — Retention & Rewards</b></summary>

These are your best customers. They buy often and spend the most.

- Offer **VIP-exclusive early access** to new products
- Send **personalized "Thank You" gifts**
- **Avoid heavy discounting** — they buy at full price; discounts devalue the relationship
- Invite them to **loyalty programs or ambassador initiatives**

</details>

<details>
<summary><b>⭐ Loyalists — Upselling</b></summary>

Consistently engaged but not yet at VIP spending levels.

- Recommend **higher-value products or bundles** to increase AOV
- Use **"Customers like you also bought..."** emails
- Highlight **premium product tiers** to nudge toward VIP status

</details>

<details>
<summary><b>🛒 Regular Customers — Engagement</b></summary>

They like your brand but aren't fully committed.

- Send **regular newsletters** to stay top-of-mind
- Use **personalized "Recommended for You"** email campaigns
- Introduce a **loyalty points scheme** to incentivize repeat purchasing

</details>

<details>
<summary><b>⚠️ At-Risk — Win-Back Campaign</b></summary>

Haven't purchased in ~3 months. Churn is imminent.

- Send **"We Miss You" emails** with time-limited discount codes
- Use **urgency messaging** ("Your reward expires in 48 hours")

</details>

<details>
<summary><b>💤 Lost — Low-Cost Automation</b></summary>

Gone for 5+ months. Bought once and never returned.

- **Don't invest heavy ad budget** here
- Place in a **low-frequency automated drip** sequence (1–2 emails/month)
- Focus resources on higher-value segments instead

</details>

---