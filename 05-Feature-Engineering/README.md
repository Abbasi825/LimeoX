# 05 - Feature Engineering

## Project Phase

This folder documents the Feature Engineering phase of the LimeoX news article project.

## Uploaded Files

- `feature_engineering.ipynb` - cleaned, code-only feature engineering notebook.
- `feature_engineering_sample_10.csv` - 10-row sample with article metadata and PCA feature columns.
- `feature_engineering_summary.json` - complete run counts, experiment results, selected model, and feature shapes.
- `feature_engineering_config.json` - model, dimension, preprocessing, and experiment settings.
- `requirements.txt` - Python libraries used in feature engineering.

## Feature Engineering Method

The pipeline created two representations:

1. **TF-IDF + Truncated SVD**
   - Text normalization and English stop-word removal
   - 1-2 gram vocabulary
   - Up to 42,909 sparse features
   - 256-dimensional Truncated SVD representation
   - Explained variance: 0.1191

2. **Transformer embeddings + PCA**
   - Model: `sentence-transformers/all-MiniLM-L6-v2`
   - Weighted title and summary text
   - Title weight: 0.35
   - Summary weight: 0.65
   - 384-dimensional semantic embedding
   - 128-dimensional PCA representation
   - PCA explained variance: 0.7758

## Experiment Results

A random 8,000-row sample and 15 clusters were used for comparison. Labels were used only as a noisy source-topic evaluation proxy.

The best result was `emb_weighted`:

- KNN-10 purity: 0.5936
- K-Means NMI: 0.5122
- Silhouette: 0.0406

## Dataset Summary

- Input rows: 49,944
- Rows with features: 49,944
- Invalid text excluded: 0
- Full embeddings: 49,944 x 384
- PCA embeddings: 49,944 x 128
- TF-IDF/SVD embeddings: 49,944 x 256
- TF-IDF sparse matrix: 49,944 x 42,909

The `emb_row` column maps a CSV row to the corresponding row in each NumPy feature file.

## Sample Policy

The uploaded sample contains exactly 10 rows and includes:

- article IDs and source metadata
- title, summary, and publication information
- `emb_row`
- selected PCA feature columns `f000` to `f127`

Full article text, full 49,944-row CSV, full embedding arrays, and fitted model binaries are not public GitHub files.

## Run Instructions

```bash
pip install -r requirements.txt
jupyter notebook feature_engineering.ipynb
```
