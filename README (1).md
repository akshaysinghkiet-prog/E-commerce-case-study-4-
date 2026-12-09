# E-Commerce Customer Segmentation

A machine learning case study that segments online retail customers using **RFM (Recency, Frequency, Monetary) analysis**. The notebook applies **K-Means** and **DBSCAN** clustering, uses **PCA** and **t-SNE** for two-dimensional visualization, and translates the resulting K-Means clusters into marketing personas.

## Project Overview

The goal is to identify groups of customers with similar purchasing behaviour so that marketing actions can be tailored to each group.

The workflow in the notebook:

1. Load and combine the two yearly sheets of the Online Retail II dataset.
2. Clean the transaction data.
3. Calculate customer-level RFM features.
4. Apply log transformation and standard scaling.
5. Explore cluster counts for K-Means using the elbow method and silhouette score.
6. Fit and compare K-Means and DBSCAN.
7. Visualize the segments using PCA and t-SNE.
8. Profile clusters and assign marketing personas.
9. Export customer-level and cluster-level results.

## Dataset

The notebook expects an Excel file named `online_retail_II.xlsx`, containing these sheets:

- `Year 2009-2010`
- `Year 2010-2011`

The analysis uses transaction fields including `Invoice`, `InvoiceDate`, `Customer ID`, `StockCode`, `Quantity`, `Price`, and `Country`.

**Dataset note:** The Excel dataset is not embedded in this repository/notebook. Place it in the working directory or update the file path in the notebook before running it. The notebook currently uses a Google Colab path:

```python
file = '/content/online_retail_II.xlsx'
```

## RFM Features

Each customer is represented by three metrics:

| Feature | Meaning | Calculation |
|---|---|---|
| Recency | How recently the customer purchased | Days between the reference date and the customer's latest invoice |
| Frequency | How often the customer purchased | Number of unique invoices |
| Monetary | How much the customer spent | Sum of `Quantity × Price` across valid transactions |

The reference date is set to one day after the latest transaction date in the cleaned dataset.

## Data Preparation

The notebook performs the following cleaning steps:

- Fills missing product descriptions with `Unknown Product`.
- Removes rows with missing `Customer ID`.
- Removes duplicate records.
- Excludes cancelled invoices (invoice numbers beginning with `C`).
- Removes records with non-positive quantities or prices.
- Calculates transaction revenue as `Quantity × Price`.

The RFM features are then transformed with `numpy.log1p()` to reduce skewness and standardized with `StandardScaler` before clustering.

## Methods and Configuration

### K-Means

- Uses the elbow method (WCSS/inertia) and silhouette scores to examine values of K from 2 to 10.
- Compares K-Means solutions with K=2 and K=4.
- Uses **K=4** for the final customer segmentation.
- Configuration: `random_state=42`, `n_init=10`.

### DBSCAN

- Explores neighbourhood distance using a 5-nearest-neighbour distance plot.
- Tests `eps` values of `0.30`, `0.35`, `0.40`, `0.45`, and `0.50`.
- Uses `eps=0.35` and `min_samples=5` for the final DBSCAN run.
- Treats label `-1` as noise.

### Dimensionality Reduction

- **PCA:** Reduces the standardized RFM features to two principal components for visualization and reports the explained variance.
- **t-SNE:** Produces a two-dimensional visualization using `perplexity=30`, `learning_rate='auto'`, `init='pca'`, and `random_state=42`.

PCA and t-SNE are used to visualize the customer segments; the clustering is performed on the scaled RFM feature data.

## Results and Interpretation

The notebook selects K-Means with four clusters as its primary segmentation model. It assigns the following personas to the K-Means cluster labels:

| Cluster | Persona | Suggested marketing action |
|---:|---|---|
| 0 | Dormant Customers | Win-back campaigns and discounts |
| 1 | Potential Loyalists | Loyalty points and cross-selling |
| 2 | Champions / VIPs | VIP rewards and exclusive offers |
| 3 | At-Risk Customers | Personalized reactivation campaigns |

These persona names and strategies are the notebook's assigned interpretations. Review the generated cluster profile (Recency, Frequency, and Monetary averages/medians) before using them in a real campaign.

The notebook records the following silhouette scores in its model-comparison chart:

- K-Means: **0.3746**
- DBSCAN: **0.1201**

The comparison is also calculated on the same subset of non-noise observations for DBSCAN. Silhouette scores should be interpreted alongside cluster profiles, cluster sizes, and the business objective.

## Tech Stack

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook / Google Colab

## Setup and Usage

1. Clone or download this project.
2. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
   ```

3. Download the Online Retail II Excel dataset and place `online_retail_II.xlsx` in the expected location.
4. Open `E-Commerce Customer Segregation.ipynb` in Jupyter Notebook or Google Colab.
5. Update the dataset path if needed.
6. Run the notebook cells in order.

## Generated Outputs

The notebook exports the following CSV files:

| File | Contents |
|---|---|
| `customer_segmentation_final.csv` | Customer-level RFM values, K-Means cluster, DBSCAN cluster, and persona |
| `customer_segment_profiles.csv` | K-Means cluster-level customer profiles and marketing personas |
| `dbscan_cluster_profiles.csv` | DBSCAN cluster profiles |
| `final_customer_segmentation.csv` | Customer-level segmentation export (also saved earlier in the notebook) |
| `final_cluster_profiles.csv` | K-Means cluster profiles (also saved earlier in the notebook) |

The notebook also creates PCA, t-SNE, DBSCAN, and dashboard visualizations. Some cells use Google Colab's `files.download()` to download the exported files.

## Project Structure

```text
.
├── E-Commerce Customer Segregation.ipynb
├── online_retail_II.xlsx          # Add the dataset; not included
└── README.md
```

## Possible Future Improvements

- Validate persona names against detailed cluster statistics and domain knowledge.
- Experiment with alternative scaling and outlier-treatment strategies.
- Tune DBSCAN parameters systematically and investigate the effect of noise points.
- Evaluate additional clustering algorithms and cluster-quality measures.
- Turn the exported segment profiles into a repeatable customer analytics workflow.

---

*This project is an exploratory customer-segmentation analysis. Its cluster labels describe patterns in the supplied transaction data and should not be treated as verified customer attributes.*
