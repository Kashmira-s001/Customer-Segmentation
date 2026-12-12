# Customer Segmentation Using K-Means Clustering

## 1. Project Overview

This project applies **K-Means clustering**, an unsupervised machine learning algorithm, to segment mall customers based on their annual income and spending behaviour.

The objective is to identify distinct customer groups and derive actionable business insights that can support targeted marketing strategies and customer relationship management.

## 2. Problem Statement

Businesses often treat customers as a single group despite differences in purchasing behaviour and income levels.

This project addresses the problem by grouping customers with similar characteristics into meaningful segments using clustering techniques.

## 3. Dataset Description

## 3. Dataset Description

**Dataset:** Mall Customer Segmentation Data

**Dataset Source:** [Kaggle - Customer Segmentation Tutorial in Python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

**Dataset Size:** 200 rows and 5 columns.

### Features

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands |
| Spending Score (1-100) | Spending behaviour score |

## 4. Technologies Used

- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 5. Methodology

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Inspection:** Examined data types, missing values, duplicates and descriptive statistics.
3. **Exploratory Data Analysis:** Analysed customer age, income and spending patterns using visualizations.
4. **Feature Selection:** Selected Annual Income and Spending Score for customer segmentation.
5. **Feature Scaling:** Applied StandardScaler to standardize the selected features.
6. **Model Selection:** Evaluated different cluster counts from K = 2 to K = 10.
7. **Model Training:** Applied K-Means clustering with K = 5.
8. **Cluster Profiling:** Analysed customer characteristics and generated business recommendations.

## 6. Model Evaluation

Four evaluation metrics were used to assess clustering quality.

| Metric | K = 5 Result | Interpretation |
|---|---:|---|
| Inertia | 65.5684 | Within-cluster sum of squared distances |
| Silhouette Score | 0.5547 | Highest among tested K values |
| Davies-Bouldin Index | 0.5722 | Lowest among tested K values |
| Calinski-Harabasz Score | 248.6493 | Strong cluster separation score |

K = 5 was selected based on the combined evaluation results, particularly the highest Silhouette Score and lowest Davies-Bouldin Index among the tested values, along with the interpretability of the resulting customer segments.

## 7. Customer Segmentation Results

The model identified five customer segments.

| Cluster | Customers | Percentage | Segment |
|---|---:|---:|---|
| 0 | 81 | 40.5% | Moderate income, moderate spending |
| 1 | 39 | 19.5% | High income, high spending |
| 2 | 22 | 11.0% | Low income, high spending |
| 3 | 35 | 17.5% | High income, low spending |
| 4 | 23 | 11.5% | Low income, low spending |

### Key Findings

- Cluster 0 represents the largest customer segment, accounting for 40.5% of the dataset.
- Cluster 1 contains high-income customers with high spending scores.
- Cluster 2 consists of relatively young customers with lower incomes but high spending scores.
- Cluster 3 represents high-income customers with relatively low spending scores.
- Cluster 4 contains customers with lower incomes and lower spending scores.

## 8. Business Recommendations

| Segment | Recommended Strategy |
|---|---|
| Moderate income, moderate spending | Loyalty programs and personalized offers |
| High income, high spending | Premium products and exclusive rewards |
| Low income, high spending | Affordable bundles and budget-friendly promotions |
| High income, low spending | Personalized campaigns and preference analysis |
| Low income, low spending | Value-oriented products and cost-effective promotions |

## 9. Project Outputs

The notebook generates the following CSV files:

- `mall_customers_with_clusters.csv`: Customer records with assigned cluster labels.
- `cluster_profile.csv`: Summary statistics for each customer segment.
- `model_selection_metrics.csv`: Evaluation metrics for different cluster counts.

## 10. Limitations

- The dataset contains only 200 customer records.
- The Spending Score is provided in the dataset and is not calculated from actual transaction histories.
- Customer segmentation is based on selected features and may change with additional data.
- The identified clusters describe patterns in the available dataset and do not guarantee future customer behaviour.

## 11. Conclusion

This project demonstrates how unsupervised machine learning can identify meaningful customer groups from demographic and spending-related information.

The five-segment solution provides insights into customer behaviour and illustrates how clustering can support more targeted marketing and customer engagement strategies.

## 12. Repository Structure

```text
Customer-Segmentation/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebooks/
│   └── Customer_Segmentation_Final.ipynb
│
├── outputs/
│   ├── mall_customers_with_clusters.csv
│   ├── cluster_profile.csv
│   └── model_selection_metrics.csv
│
├── README.md
└── requirements.txt
```

## 13. How to Run the Project

1. Clone this repository.
2. Install the required dependencies.
3. Open the Jupyter Notebook.
4. Run all cells sequentially.

```bash
pip install -r requirements.txt
```

## Dataset Attribution

The dataset used in this project is publicly available on Kaggle.
All analysis, preprocessing, clustering, visualizations, and
business interpretations were performed as part of this project.

Dataset: Mall Customer Segmentation Data
Source: Kaggle

---

**Author:** Kashmira Shelar  
**Project:** Customer Segmentation Using K-Means Clustering