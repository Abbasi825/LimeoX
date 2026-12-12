# Pre2 News Articles Classification Project

An end-to-end machine learning pipeline for collecting, cleaning, validating, summarizing, clustering, labeling, training, and evaluating news articles. The repository documents a complete LimeoX NLP workflow and includes public samples and summaries; full scraped text, databases, embedding arrays, and trained model binaries are intentionally not committed.

## Project Result

The pipeline produces 14 reviewed article categories and fine-tunes `FacebookAI/roberta-base` on cluster-derived pseudo-labels.

The held-out test report contains:

| Metric | Result |
|---|---:|
| Test examples | 8,750 |
| Accuracy | 92.87% |
| Macro F1 | 92.71% |
| Weighted F1 | 92.87% |
| Test loss | 0.4978 |

These metrics measure agreement with the reviewed cluster pseudo-labels. They are not evidence of independently verified newsroom-truth accuracy.

## Pipeline

| Stage | Purpose | Main outputs |
|---|---|---|
| 01 - Data Scraping | Discover and collect articles from RSS feeds and XML sitemaps | Source registry, metadata samples, scraping configuration and summary |
| 02 - Data Preprocessing | Clean fields, normalize URLs and timestamps, detect quality issues | 49,995 clean rows, review/rejection flags and preprocessing summary |
| 03 - Data Validation | Apply schema and quality rules, log issues and assign dispositions | ACCEPT/WARNING/QUARANTINE report and field completeness data |
| 04 - Data Summarization | Generate concise article summaries with a sequence-to-sequence model | 49,944 summaries and a public 10-row sample |
| 05 - Feature Engineering | Build TF-IDF/SVD and transformer/PCA representations | 49,944 embeddings and a 128-column PCA sample |
| 06 - Clustering | Compare clustering methods and select a 15-cluster result | PCA K-Means assignments, uncertainty flags and cluster metrics |
| 07 - Cluster Labeling | Generate and manually review cluster labels | 14 final labels plus one rejected cluster |
| 08 - Model Training | Split reviewed labels and fine-tune RoBERTa | 43,748 reviewed unique rows and a 70/10/20 split |
| 09 - Model Evaluation | Test the fine-tuned model and analyze class errors | Test report, predictions, incorrect samples and confusion matrix |

## Dataset and Processing Summary

- Historical scraping database: 103,051 rows
- Historical source labels: 91
- Presentation/balanced dataset: 49,995 rows across 15 source categories
- Preprocessing input: 49,995 rows
- Validation disposition:
  - 49,960 accepted
  - 35 warning
  - 0 quarantined
- Summaries and feature rows: 49,944
- Selected clusters: 15
- Assigned articles: 44,949
- Uncertain articles: 4,995 (10%)
- Reviewed model corpus after exclusions: 43,748 unique rows
- Training/validation/test split: 30,623 / 4,375 / 8,750

The 35 validation warnings are rows that may contain block, CAPTCHA, or access-error text. The preprocessing and validation stages kept these rows for review rather than automatically quarantining them.

## Feature Engineering

Two representations were built:

- **TF-IDF + Truncated SVD:** 42,909 sparse features reduced to 256 dimensions; 11.91% explained variance.
- **Transformer embeddings + PCA:** weighted title/summary embeddings from `sentence-transformers/all-MiniLM-L6-v2`, reduced from 384 to 128 dimensions; 77.58% explained variance.

An 8,000-row experiment used the weighted embeddings as the preferred representation. Its reported KNN-10 purity was 59.36%, K-Means NMI was 51.22%, and silhouette score was 4.06%.

## Clustering

K-Means with 15 clusters on 128-dimensional PCA embeddings was selected as the primary result.

- Stability: adjusted Rand index 0.8296 across seeds
- Silhouette: 0.1218
- Davies-Bouldin index: 3.4146
- Calinski-Harabasz score: 746.1989
- Mean intra-cluster cosine similarity: 0.4302
- NMI against source-category references: 0.5595

Source categories were reference labels only and were not used to fit the clustering model.

## Final Categories

The cluster-labeling stage produced 14 reviewed categories:

- Automotive & Transport
- Climate Policy
- Crime and Legal News
- Education
- Film, TV and Music
- Food and Recipes
- Health and Medicine
- Islam
- Space and Astronomy
- Sports
- Technology Companies
- Travel Guides
- U.S. Politics
- Video Games

Cluster 14 was rejected and has no final label. Labels describe discovered semantic topics rather than guaranteed editorial ground truth.

## Model Training

The training stage uses:

- Base model: `FacebookAI/roberta-base`
- Maximum sequence length: 256 tokens
- Batch size: 32
- Learning rate: 2e-5
- Epochs: 6
- Weight decay: 0.1
- Warmup ratio: 0.06
- Early stopping patience: 3
- Seed: 42
- Mixed precision: enabled

Rows that were rejected, uncertain, or otherwise not eligible for the reviewed pseudo-label set were excluded before splitting. The public repository contains samples and metrics rather than the full training corpus or trained checkpoint.

## Repository Structure

```text
01-Data-Scraping/
02-Data-Preprocessing/
03-Data-Validation/
04-Data-Summarization/
05-Feature-Engineering/
06-Clustering/
07-Cluster-Labeling/
08-Model-Training/
09-Model-Evaluation-and-Iteration/
```

Each stage folder contains a stage README or report, a requirements file, configuration, public samples, notebooks, and/or summary JSON files where available.

## Public Data Policy

The repository avoids publishing:

- Full scraped article databases
- Full article text and large text datasets
- Full feature and embedding arrays
- Trained model checkpoints
- Scraping logs and temporary outputs

Public CSV samples contain metadata and review, clustering, or model fields intended for demonstrating the pipeline. The 04 and 05-stage samples contain content or summary fields where documented in those stages; users should verify source reuse rights before using or redistributing article text.

## Running a Stage

Most stage notebooks require their local `requirements.txt` dependencies.

```bash
cd 02-Data-Preprocessing
pip install -r requirements.txt
jupyter notebook Preprocessing.ipynb
```

Notebook locations and stage-specific dependencies are documented inside each stage folder. GPU access is recommended for summarization and model training.

Cluster labeling additionally requires a local Ollama server:

```bash
ollama run qwen3:1.7b
cd ../07-Cluster-Labeling
pip install -r requirements.txt
jupyter notebook Cluster-Labeling.ipynb
```

## Important Limitations

- Article source text may have licensing or reuse restrictions.
- Cluster labels and source categories are pseudo-labels, not independent ground-truth annotations.
- The test report measures model agreement with the reviewed pseudo-label set.
- HDBSCAN and other experimental clustering outputs are reference experiments, not the final model labels.
- No repository-level license is currently declared.
- Full reproducibility requires the original private/full datasets and binary artifacts excluded from this repository.
