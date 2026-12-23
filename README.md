<h1 align="center">Team Analytics Avengers</h1>

# Cereal Product Segmentation for Nutritional Strategy

## Brief Problem Statement
In the consumer packaged goods (CPG) breakfast cereal market, manufacturers and retailers must position existing SKUs and identify underserved nutritional niches amid rising demand for high-protein, low-sugar, and fortified foods. This project applies **three complementary unsupervised clustering paradigms**—**Partitional ($K$-Means)**, **Hierarchical Agglomerative (Ward's Linkage)**, and **Density-Based (DBSCAN)**—to **74 commercial breakfast cereals** across five continuous nutritional attributes per 100g serving (`Calories`, `Protein (g)`, `Fat`, `Sugars`, and `Vitamins and Minerals`).

### Approach
1. **Data Hygiene & Preprocessing**: Inspected schema and distributions; resolved a negative sentinel value (`Sugars = -1` for `Quaker_Oatmeal` imputed to `0`); separated non-numeric metadata (`Cereal Name`, `Manufacturer`); and applied Z-score standardization (`StandardScaler`).
2. **$K$-Means Clustering**: Evaluated $k \in [2, 10]$ via Elbow (Inertia) and Silhouette Analysis; selected $k = 5$ and profiled cluster centroids and manufacturer share.
3. **Hierarchical Clustering**: Built a pairwise Euclidean distance matrix and Ward's minimum variance dendrogram; validated $k = 5$ cutoffs against $K$-Means using the Adjusted Rand Index (ARI).
4. **DBSCAN & Outlier Detection**: Tuned $\epsilon = 1.3$ (`min_samples = 4`) via a $k$-distance graph to separate dense mainstream regimes from atypical nutritional formulations (Noise `-1`).
5. **Latent Space Visualization**: Projected the 5D standardized feature space onto 2D Principal Component axes (PCA, capturing 63.2% variance) for cross-model boundary comparison.

---

## Summary of Findings
- **Five Distinct Market Segments ($K$-Means, $k = 5$, Inertia = `132.00`, Silhouette = `0.3284`)**:
  - *Everyday Light Classics* ($n = 25$): ~95 kcal, 3.0g sugar, 19% vitamins.
  - *Kids' High-Sugar* ($n = 22$): ~112 kcal, 11.8g sugar, 1.7g protein.
  - *Calorie-Dense / Granola* ($n = 12$): ~122 kcal, 8.3g sugar, higher fat.
  - *High-Protein Functional* ($n = 9$): ~90 kcal, 4.6g protein, 3.3g sugar, 22% vitamins.
  - *100% Vitamin-Fortified* ($n = 6$): ~117 kcal, 100% vitamins & minerals.
- **Hierarchical Consensus**: Ward's linkage isolates the *100% Vitamin-Fortified* branch at the top of the dendrogram, confirming fortification as the strongest macro-differentiator, with an **ARI of `0.5333`** against $K$-Means ($k = 5$).
- **Density-Isolated Outliers (DBSCAN, $\epsilon = 1.3$, `min_samples = 4`)**: Identifies **2 dense core clusters** ($n = 58$ mainstream, $n = 4$ 100%-fortified low-sugar) with a **non-noise Silhouette of `0.4510`**, while isolating **12 unique cereals (`-1`)**—including ultra-high-protein (`Cheerios`, `Special_K`, `Quaker_Oatmeal`), ultra-low-calorie (`All-Bran_with_Extra_Fiber`, `Puffed_Rice`, `Puffed_Wheat`), and calorie/fat extremes (`Mueslix_Crispy_Blend`, `100%_Natural_Bran`).
- **Strategic White Spaces**:
  1. **High-Protein + 100% Fortified**: Currently uncontested—high-protein cereals sit at 0–25% vitamins, while 100%-fortified cereals average only 2.67g protein.
  2. **Fortification Duopoly**: Post, Quaker Oats, Nabisco, and Ralston Purina have **0 products** in the 100% Vitamin-Fortified segment (held exclusively by Kelloggs and General Mills).

---

## Repository Structure
| File | Description |
| :--- | :--- |
| `cereal_data.csv` | Original dataset (74 cereals, 7 columns) |
| `01_KMeans_Clustering.ipynb` | Executed $K$-Means notebook (EDA, Elbow/Silhouette, PCA, profiling) |
| `02_Hierarchical_Clustering.ipynb` | Executed Hierarchical notebook (Ward dendrogram, cutoffs, ARI alignment) |
| `03_DBSCAN_Clustering.ipynb` | Executed DBSCAN notebook ($k$-distance tuning, outliers, 3-model comparison) |
| `figures/` | Exported high-resolution charts and cluster label CSVs |
| `README.md` | Project overview, methodology, and key findings |

---

## How to Reproduce
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
jupyter notebook
```
Run `01_KMeans_Clustering.ipynb`, `02_Hierarchical_Clustering.ipynb`, and `03_DBSCAN_Clustering.ipynb` in order.
