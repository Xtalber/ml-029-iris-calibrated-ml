# Iris Botanical — Calibrated Probability Pipeline

Botanical Taxonomy: Probability-calibrated and threshold-evaluated predictive modeling on the Iris Botanical dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`ExtraTrees`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.9333, f1=0.9333 |
| RandomForest | accuracy=0.9333, f1=0.9333 |
| ExtraTrees | accuracy=0.9667, f1=0.9666 |
| HistGradientBoosting | accuracy=0.9, f1=0.8997 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-02-26`) represent a synthetic retrospective demonstration timeline.
