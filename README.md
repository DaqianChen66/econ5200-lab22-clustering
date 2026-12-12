# econ5200-lab22-clustering
I used ten World Bank development indicators for 209 economies to diagnose a K-Means pipeline and choose a useful number of clusters.

## Methodology

- I filled missing indicator values with column medians and standardized the ten columns before fitting K-Means.
- I calculated within-cluster sum of squares (WCSS) and silhouette for k = 2 through 8 with ten initializations per fit.
- I compared cluster medians and cross-tabulated the cluster assignments against the World Bank income groups.

## Key findings

- The original analysis used raw units, so GDP per person dominated the distances. It scored every silhouette with the same four-cluster labels and reported k = 8 because that gave the smallest WCSS among the models it tried.
- After correction, silhouettes ranged from 0.1846 to 0.2729. I chose k = 2, which had the highest silhouette. WCSS kept falling as k increased, and the silhouette suggests overlap between the two groups.
- The clusters contain 86 and 123 economies. Their median life expectancies are 67.4 and 78.0 years, and their median internet-use rates are 41.5% and 89.5%. All 25 low-income economies are in the first group and 76 of 78 high-income economies are in the second.

## Run the notebook

From this folder, open [the notebook](lab_ch22_diagnostic.ipynb) in Jupyter and run all cells. Install the analysis dependencies in the kernel's environment with:

```bash
python -m pip install "scikit-learn>=1.8,<1.10" "matplotlib>=3.8,<3.12" pandas
```

I verified the run with scikit-learn 1.9.1. The [course data snapshot](data/lab-ch22-wdi-2026-10.csv.gz) is bundled, and the notebook checks its MD5 before using it. The notebook also contains the executed tables and elbow and silhouette plots.****
