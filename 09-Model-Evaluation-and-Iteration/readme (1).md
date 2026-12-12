# Phase 09 - Model Evaluation and Iteration

This directory contains the testing, pipeline verification, and iteration resources used to evaluate the fine-tuned RoBERTa model on the held-out test dataset partition (20% of total reviewed corpus).

## Contents
- `model_evaluation.ipynb`: Clean Jupyter notebook loading final checkpoint results, tracking scores, and running error analysis.
- `test_report.json`: Comprehensive report holding overall scores (Accuracy: ~91%+) and per-class precision/recall values.
- `step9_confusion_matrix_plot.png`: Heatmap plot illustrating target vs. predicted class counts.
- `step9_confusion_matrix_sample.csv` / `test_predictions_sample.csv` / `step9_incorrect_articles_sample.csv`: Slices of classification statistics and actual failure instances.
- `config.json`: Details on evaluated metrics, targets, and tracking setups.
- `requirements.txt`: Package versions required for reproduction of plots and computation.

## How to Run
1. Install evaluation packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Run `model_evaluation.ipynb` to dynamically plot heatmap values and load errors.
