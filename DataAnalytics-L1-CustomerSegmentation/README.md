# 👥 Customer Segmentation Analysis (RFM + K-Means)
**Oasis Infobyte SIP: Data Analytics · Level 1 · Task 2**

## Objective
Group an e-commerce company's customers into distinct segments based on purchasing behaviour, so marketing can target each group differently.

## Dataset
[Online Retail (UCI)](https://archive.ics.uci.edu/dataset/352/online+retail): 541,909 transactions from a UK online gift retailer (Dec 2010 – Dec 2011). It is stored as `data/online_retail.csv.gz` (compressed to fit GitHub's upload limits), and pandas reads it directly.

## Tech Stack
Python · pandas · NumPy · scikit-learn (KMeans, StandardScaler) · matplotlib · seaborn · Jupyter Notebook

## Method
1. **Cleaning:** removed rows with no CustomerID (24.9%), duplicates, cancellations and zero/negative prices, leaving 392,692 rows from 4,338 customers
2. **Descriptive stats:** average order value (£480), purchase frequency (4.27 orders/customer), customer lifetime value, one-time buyer share (34%)
3. **RFM features:** Recency (days since last order), Frequency (distinct invoices), Monetary (total spend)
4. **log(1+x) transform + StandardScaler** to handle heavy skew before distance-based clustering
5. **K-Means:** Elbow Method plus silhouette score, giving **K = 4**
6. Cluster scatter plots (3 feature pairs + 3D view), profiles, size chart and marketing actions

## Segments
| Segment | Customers | Avg Recency | Avg Orders | Avg Spend | Revenue share | Action |
|---|---|---|---|---|---|---|
| 🟢 Champions | 713 (16%) | 12 days | 13.8 | £8,088 | **65%** | VIP tier, account managers, early access, referrals |
| 🔵 Potential Loyalists | 1,166 (27%) | 72 days | 4.1 | £1,802 | 24% | Personalised recommendations, reorder reminders, free-shipping threshold |
| 🟠 New / Recent | 837 (19%) | 18 days | 2.2 | £557 | 5% | Welcome series, second-purchase discount |
| 🔴 At Risk / Lost | 1,622 (37%) | 182 days | 1.3 | £341 | 6% | Low-cost win-back emails, exit survey |

## Screenshots
| | |
|---|---|
| ![Elbow](images/03_elbow_silhouette.png) | ![Segment sizes](images/06_segment_sizes.png) |
| ![Clusters](images/04_cluster_scatter.png) | ![Profiles](images/07_profile_heatmap.png) |

## Output
`customer_segments.csv`: every customer with their R, F, M values, cluster number and segment name.

## How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook Customer_Segmentation.ipynb
```
