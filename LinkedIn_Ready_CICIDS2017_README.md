# CICIDS2017 Multiclass Network Intrusion Detection System

A machine-learning project that classifies network traffic flows into benign traffic and multiple attack categories using the CICIDS2017 dataset.

This project compares three supervised learning approaches:
- Random Forest
- XGBoost
- Artificial Neural Network (MLP)

The training pipeline preprocesses the data, trains and evaluates the models, and selects the best-performing model using **macro-F1 score**. A Streamlit dashboard lets a user upload a CICIDS-style CSV file and view predictions.

> **Important:** This is an educational/research prototype. It is not a production-grade intrusion prevention system or a replacement for network security controls.

## Project objectives

- Build a multiclass network intrusion detection model.
- Distinguish benign traffic from several attack types.
- Compare tree-based models with a neural-network baseline.
- Evaluate performance using class-sensitive metrics.
- Provide a simple interface for testing predictions.

## Dataset

The project uses four CICIDS2017 CSV files:

- `Monday-WorkingHours.pcap_ISCX.csv`
- `Tuesday-WorkingHours.pcap_ISCX.csv`
- `Wednesday-workingHours.pcap_ISCX.csv`
- `Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX(1).csv`

The labels represented in the supplied files include:

`BENIGN`, `DoS Hulk`, `DoS GoldenEye`, `DoS slowloris`, `DoS Slowhttptest`, `FTP-Patator`, `SSH-Patator`, `Web Attack - Brute Force`, `Web Attack - XSS`, `Web Attack - SQL Injection`, and `Heartbleed`.

The data is highly imbalanced. In particular, the supplied Thursday capture contains very few SQL Injection and Heartbleed examples. Results for these rare classes should therefore be interpreted cautiously.

## Models compared

| Model | Purpose |
|---|---|
| Random Forest | Tree-ensemble baseline for tabular traffic features |
| XGBoost | Gradient-boosted tree model |
| MLP (ANN) | Feed-forward neural-network baseline |

The final model is selected by macro-F1 rather than accuracy alone, so that performance across minority classes is considered.

## Project structure

```text
cicids2017_multiclass_nids/
├── app.py
├── train.py
├── requirements.txt
├── README.md
├── data/
│   └── [place the four CICIDS2017 CSV files here]
└── artifacts/
    └── [created after training]
```

## Requirements

- Python 3.10 or 3.11 recommended
- 16 GB RAM recommended
- Packages listed in `requirements.txt`

## Installation

Create and activate a virtual environment from the project directory.

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### macOS / Linux

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Place the four dataset CSV files in the `data/` directory. Keep their filenames unchanged unless you also update the file paths in the training script.

## Train the models

Run the default training workflow:

```bash
python train.py
```

The default workflow reads the large CSV files in chunks and caps the number of records retained per class to make training more manageable.

For a quicker first run:

```bash
python train.py --per-class-cap 15000
```

For a larger sample:

```bash
python train.py --per-class-cap 120000
```

The cap is a sampling limit per class; it does not mean that every original row is used for model fitting.

The training pipeline:
1. Reads the supplied CSV files in chunks.
2. Normalizes the malformed Web Attack label encoding found in the Thursday file.
3. Removes flow identifiers, IP addresses and timestamps to reduce identity/time leakage.
4. Converts predictors to numeric values and handles infinite and missing values.
5. Removes constant features.
6. Performs a stratified train/test split.
7. Fits preprocessing inside each model pipeline.
8. Trains Random Forest, XGBoost and MLP models.
9. Compares accuracy, macro-F1 and weighted-F1.
10. Saves evaluation reports and the selected model bundle.

## Run the Streamlit dashboard

After training completes:

```bash
streamlit run app.py
```

Open the local address printed in the terminal (usually `http://localhost:8501`). Upload a CICIDS-style CSV to generate predictions and download the output.

## Generated artifacts

Training outputs are saved in `artifacts/`, including:

- `best_model_bundle.joblib` — selected model and associated metadata used by the app
- Individual model `.joblib` files
- `model_comparison.json`
- Per-model classification reports
- Confusion matrices
- `training_metadata.json`

## Evaluation guidance

Do not report accuracy alone. Include:
- Macro-F1
- Weighted-F1
- Per-class precision, recall and F1-score
- Confusion matrix
- Number of test examples in each class

The default stratified random split evaluates a holdout drawn from the same combined dataset distribution. For a stronger generalization test, reserve an entire capture/day for final testing and check that duplicate flows do not appear across training and test sets.

The very small number of examples for rare classes limits the strength of any claims about those attacks. More representative data is needed before drawing reliable conclusions for those categories.

## Responsible use

Use this project for learning, experimentation and research. Validate it on appropriately separated, representative traffic before considering any operational use. Do not treat its predictions as definitive security decisions.

## Possible future improvements

- Use a day-wise or capture-wise holdout for stronger evaluation.
- Investigate duplicate-flow leakage between splits.
- Collect more examples for rare attack categories.
- Tune hyperparameters using a validation set.
- Add explainability with feature-importance or SHAP analysis.
- Monitor performance drift when traffic patterns change.

## Author / project details

Add your name, GitHub repository URL, contact details and a short project demo link here before publishing.
