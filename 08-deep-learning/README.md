# Homework 8 — Neural Networks and Deep Learning

Curly vs straight hair classifier with a fixed PyTorch reference pipeline.

## Answers

| Question | Answer |
|---|---|
| 1. Loss | `nn.BCEWithLogitsLoss()` |
| 2. Parameters | `20073473` |
| 3. Median baseline train accuracy | `0.81` |
| 4. Baseline train loss std (population) | `0.139` |
| 5. Mean augmented evaluation loss | `0.576` |
| 6. Mean last-5 augmented evaluation accuracy | `0.72` |

## Reproduce

`ash
cd 08-deep-learning
python -m pip install -r requirements-cpu.txt
# download dataset
curl -L -o data.zip https://github.com/SVizor42/ML_Zoomcamp/releases/download/straight-curly-data/data.zip
# unzip then:
python reference_train.py --data-dir data --output-dir runs/reference
`

History metrics are in `runs/reference/history_baseline.json` and `history_augmented.json`.
