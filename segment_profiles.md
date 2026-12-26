# Customer Segmentation Analysis

## Clustering Methodology

The project uses K-Means, Hierarchical Clustering and DBSCAN to identify customer groups.

Selected K-Means clusters: 2

## Customer Segment Distribution

|   KMeans_Cluster |   Customer_Count |   Percentage |
|-----------------:|-----------------:|-------------:|
|                0 |              251 |         50.2 |
|                1 |              249 |         49.8 |

## Customer Profiles

| Customer_Segment   |   Tenure |   MonthlyCharges |   TotalCharges |   SeniorCitizen |
|:-------------------|---------:|-----------------:|---------------:|----------------:|
| Budget Conscious   |    35.7  |           108.14 |        4274.98 |               1 |
| Premium Spenders   |    37.35 |           119.08 |        4201.08 |               0 |

## Business Recommendations

### Premium Spenders

- Customers: 251
- Above-average features: Tenure, MonthlyCharges
- Below-average features: TotalCharges, SeniorCitizen
- Recommendation: Offer loyalty rewards, premium services, exclusive benefits, and personalized offers based on the segment's above-average characteristics. Monitor churn indicators and introduce retention campaigns where necessary.

### Budget Conscious

- Customers: 249
- Above-average features: TotalCharges, SeniorCitizen
- Below-average features: Tenure, MonthlyCharges
- Recommendation: Offer loyalty rewards, premium services, exclusive benefits, and personalized offers based on the segment's above-average characteristics. Monitor churn indicators and introduce retention campaigns where necessary.

