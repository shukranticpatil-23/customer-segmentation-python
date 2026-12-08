# Customer Segmentation using K-Means Clustering

Segmenting customers by demographics and purchase behavior to support targeted marketing.

## Problem
A retailer treats all customers the same way. The goal is to group customers into segments that differ in value and behavior, so each group can get a suitable marketing action.

## Dataset
[Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) (Kaggle): 2,240 customers with demographics, spend by product category, purchase channels, deals used and campaign responses. After cleaning, **2,212 customers** remained.

## Tools
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Google Colab

## Approach
1. **Cleaning:** removed rows with missing income, impossible ages and an extreme income outlier, and grouped messy marital status and education labels.
2. **Feature engineering:** Age, Total_Spend (monetary), Total_Purchases (frequency), Recency, Children, Tenure_Days and Campaigns_Accepted.
3. **Preprocessing:** log-transformed the skewed Income and Total_Spend, then standardized all features with StandardScaler.
4. **Choosing k:** compared k = 2 to 8 using the elbow method, silhouette score and Davies-Bouldin index. k = 2 scored slightly higher but was too broad to act on, so I chose **k = 3**.
5. **Clustering:** K-Means, compared against Hierarchical (Ward) and Gaussian Mixture clustering.
6. **Profiling:** boxplots by segment, spend mix and a segment profile table.

## Exploratory analysis

### Spend by product category and purchase channel
Wine and meat make up most of the revenue, and in-store is the main purchase channel.

![Spend and channels](images/spend_and_channels.png)

### Correlation between clustering features
Income, Total_Spend and Total_Purchases are strongly related. Income and web visits per month are negatively related.

![Correlation heatmap](images/correlation_heatmap.png)

## Choosing the number of clusters
k = 3 gives a good balance between cluster quality and business usefulness.

![Choosing k](images/choose_k.png)

## Model quality
| Metric | Value |
|---|---|
| Silhouette | 0.233 |
| Davies-Bouldin | 1.554 |
| Calinski-Harabasz | 702.5 |

The silhouette score is moderate, so segments overlap at their edges. This is common with real customer data.

## Segments

### How the segments differ
![Boxplots by segment](images/boxplots_by_segment.png)

### Segment profile table
![Segment profiles](images/segment_profiles.png)

### Results
| Segment | Customers | Share of revenue | Income | Avg spend | Children | Deal purchases |
|---|---|---|---|---|---|---|
| Affluent Big Spenders | 793 (35.8%) | **68.3%** | 72,329 | 1,156 | 0.4 | 1.3 |
| Budget Browsers | 900 (40.7%) | **5.2%** | 32,748 | 77 | 1.2 | 1.8 |
| Deal-Seeking Families | 519 (23.5%) | **26.6%** | 54,147 | 688 | 1.3 | 4.7 |

### Revenue share and recommended actions (notebook output)
![Revenue share](images/revenue_share.png)

## Key findings
- Affluent Big Spenders are about a third of customers but generate over two-thirds of revenue.
- Budget Browsers are the largest group but add only about 5% of revenue.
- Deal-Seeking Families buy often, mostly through discounts and the website.
- Recency did not separate the segments. Income, spend and family size drive them.

## Recommended actions
- **Affluent Big Spenders:** loyalty tier, early access to premium wine and meat, personalized bundles. Protect this group first.
- **Budget Browsers:** low-cost welcome offers and entry-level bundles to raise basket size, without heavy discounting.
- **Deal-Seeking Families:** family bundles and time-limited coupons through email and app.

## Limitations
- Moderate silhouette score, so segment boundaries are soft.
- A single snapshot in time, with no tracking of customers moving between segments.
- K-Means assumes roughly round clusters.

## Next steps
- A/B test the recommended campaigns.
- Track segment migration over time.
- Build a Streamlit app that assigns a new customer to a segment.
- Build a Power BI dashboard with segment slicers.

## How to run
1. Download `marketing_campaign.csv` from the Kaggle link above.
2. Open `Customer_Segmentation.ipynb` in Google Colab.
3. Run all cells and upload the CSV when prompted.
