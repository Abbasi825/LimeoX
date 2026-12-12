# Phase 08 - Model Training (Fine-Tuning)

This folder contains the setup and scripts to fine-tune the pretrained `FacebookAI/roberta-base` model on reviewed category pseudo-labels.

## Contents
- `model_training.ipynb`: Clean Jupyter Notebook detailing the data splitting, stratified partitions, and fine-tuning convergence curves.
- `config.json`: Hyperparameter settings and model configuration.
- `requirements.txt`: Package dependencies required to reproduce the environment.
- `train_sample.csv` / `validation_sample.csv` / `test_sample.csv`: Previews showing the top 10 rows of the respective datasets.
- `label_map.json`: Category name to numerical label mapping used for fine-tuning.
- `data_manifest.json`: Overview of the data distribution, exclusions, and target mappings.

## How to Run
1. Ensure your dependencies are installed:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `model_training.ipynb` or execute your training script in a GPU-enabled environment.
