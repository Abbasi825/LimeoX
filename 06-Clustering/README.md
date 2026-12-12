# 06 - Clustering

## Project Phase

This folder documents the Clustering phase of the LimeoX news article project.

## Uploaded Files

- `Clustering.ipynb` - cleaned, code-only clustering notebook.
- `clustering_sample_10.csv` - 10-row metadata and cluster-assignment sample.
- `clustering_summary.json` - complete clustering run summary.
- `clustering_config.json` - clustering methods, parameters, and selection policy.
- `comparison_summary.json` - optional full-384-dimension embedding experiment.
- `comparison_metrics.csv` - metrics for the optional embedding comparison.
- `requirements.txt` - Python libraries used in clustering.

## Methods

Two clustering approaches were compared:

- K-Means on 128-dimensional PCA embeddings
- K-Means on UMAP 10-dimensional embeddings
- HDBSCAN on UMAP 10-dimensional embeddings

Candidate methods were evaluated in the original PCA/cosine embedding space using:

- Silhouette score
- Davies-Bouldin index
- Calinski-Harabasz score
- Mean cosine similarity within clusters
- Cluster-size distribution
- HDBSCAN noise fraction
- NMI against source-category reference labels

Source categories were used only as a reference for interpretation and evaluation; they were not used to fit the clustering model.

## Selected Result

- Method: `kmeans_pca`
- Number of clusters: 15
- Stability: adjusted Rand index 0.8296 across seeds
- Uncertain articles: 4,995
- Assigned articles: 44,949
- Uncertain fraction: 10%

The least confident 10% of articles were kept in the output with `cluster_id = -1`, while `cluster_assigned` contains their nearest centroid.

## Metrics on Assigned Articles

- Silhouette: 0.1218
- Davies-Bouldin: 3.4146
- Calinski-Harabasz: 746.1989
- Mean intra-cluster cosine similarity: 0.4302
- NMI vs. source reference: 0.5595

## Cluster Labels

The final run contains 15 K-Means clusters. Verified labels include:

- Technology Companies
- Film, TV and Music
- Health and Medicine
- Climate Policy
- Food and Recipes
- sports
- Travel Guides
- cars
- Education
- U.S. Politics
- Crime and Legal News
- Video Games
- Islam
- Space and Astronomy
- one label awaiting review/rejected

The cluster labels are descriptive summaries, not ground-truth classes.

## Optional Full-Embedding Comparison

A separate experiment compared full 384-dimensional embeddings with K values 15, 18, 20, and 25. It recommended `kmeans_full_embeddings_k15` by internal metric ranks, but did not replace the original PCA-based `cluster_data.csv`.

## Sample Data Policy

The GitHub sample contains exactly 10 rows with metadata and cluster assignments. Full article text and binary feature/UMAP arrays are not included.

## Run Instructions

```bash
pip install -r requirements.txt
jupyter notebook Clustering.ipynb
```
