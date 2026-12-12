# 07 - Cluster Labeling

## Project Phase

This folder documents the Cluster Labeling phase of the LimeoX news article project.

## Uploaded Files

- `Cluster-Labeling.ipynb` - cleaned, code-only cluster labeling notebook.
- `cluster_labeling_sample_10.csv` - 10-row metadata and final-label sample.
- `cluster_labels_summary.json` - complete cluster label and review summary.
- `cluster_labels_review.csv` - metadata-only 15-cluster review table.
- `cluster_labeling_config.json` - model, review, and labeling settings.
- `requirements.txt` - Python libraries used by the notebook.

## Labeling Method

Cluster labels were generated using a local Ollama LLM (`qwen3:1.7b`) from representative article titles and summaries.

The process:

1. Select representative samples for every cluster.
2. Generate a concise candidate label, shared topic, rationale, and confidence.
3. Review the candidate manually.
4. Mark a cluster as:
   - `approved`
   - `edited`
   - `rejected`
5. Apply the approved or edited label to the cluster assignments.

Labels describe semantic topics. They are not ground-truth categories.

## Review Summary

- Total clusters: 15
- Approved: 8
- Edited: 6
- Rejected: 1

## Final Labels

- 0: Technology Companies
- 1: Film, TV and Music
- 2: Health and Medicine
- 3: Climate Policy
- 4: Food and Recipes
- 5: sports
- 6: Travel Guides
- 7: cars
- 8: Education
- 9: U.S. Politics
- 10: Crime and Legal News
- 11: Video Games
- 12: Islam
- 13: Space and Astronomy
- 14: No label - cluster rejected

## Cluster 14 Note

Cluster 14 was rejected and currently has no final label. The `cluster_labels_review.csv` file records `manual_label = ""` and `review_status = "rejected"`.

## Sample Data Policy

The review table contains cluster-level metadata and labels rather than full article text. The 10-row article sample contains only article metadata, cluster assignments, and labels.

## Run Instructions

The notebook uses a local Ollama server:

```bash
pip install -r requirements.txt
ollama run qwen3:1.7b
jupyter notebook Cluster-Labeling.ipynb
```
