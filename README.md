# Fake News Classification with TF-IDF and Logistic Regression

Academic machine-learning project by Duy Anh Nguyen (UTS Machine Learning, 2026). It classifies news articles as real or fake using their headline and English-translated body text.

## Approach

- Clean text and remove 1,054 exact duplicate articles before splitting.
- Fit TF-IDF (up to 20,000 features) on training data only, then train Logistic Regression.
- Compare a stratified random split with a publisher-domain-disjoint split using StratifiedGroupKFold.
- Inspect model coefficients and publisher statistics for source-specific shortcuts.

## Validation results

| Validation split | Articles | Accuracy | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Random split | 9,136 after cleaning | 95.18% | 96.38% | 94.54% | 95.45% | 0.9920 |
| Source-disjoint | 8,715 with known publisher domain | 82.27% | 73.44% | 93.79% | 82.38% | 0.9491 |

These are **validation**, not held-out test, results. The source-disjoint result is more informative for unseen publishers, but it is based on a single split and the class distributions differ. Do not interpret the random-split accuracy as real-world performance.

## Run

1. Obtain the PolyglotFakeFacts dataset from its original source. Place the two spreadsheets named Fake.xlsx and Real.xlsx beside the notebook; the datasets are not included here.
2. Install dependencies with python -m pip install -r requirements.txt or open the notebook in Google Colab.
3. Run fake_news_classification.ipynb from top to bottom. In Colab, upload both spreadsheets to the notebook's working directory first.

The notebook has its execution outputs removed to avoid publishing article samples. The reported results come from the original run documented in the course journal. Re-run with the same data to verify them.

## Report and privacy

The redacted project journal is included as project-journal-redacted.pdf. The original dataset and student ID are not included. This is a research/classification exercise, **not** a production fact-checking service. News-source and topic biases can affect predictions.
