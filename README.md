# Kepler Exoplanet Classification

Can the physical measurements of a signal tell us whether it is a real planet? This project uses NASA's Kepler data to classify Kepler Objects of Interest (KOIs) as **confirmed planets** or **false positives**, then scores the 2,248 unresolved **candidates**.

Built for CS334 (Data Science).

## Write-ups

- Part 1, data cleaning and EDA: [Beyond the Stars: Identifying Exoplanets with Kepler Data](https://medium.com/@zainab23shaikh/beyond-the-stars-identifying-exoplanets-with-kepler-data-96317b1d48d7)
- Part 2, modeling and results: [Beyond the Stars: Machine Learning in the Search for Exoplanets](https://medium.com/@tehreem861ahmed/beyond-the-stars-machine-learning-in-the-search-for-exoplanets-3cca17b5ca53)

## Data

NASA Exoplanet Archive, Kepler Objects of Interest cumulative table (`cumulative.csv`): 9,564 signals and 50 columns.

Source: [Kepler Exoplanet Search Results (Kaggle)](https://www.kaggle.com/datasets/nasa/kepler-exoplanet-search-results)

## What the notebook does

1. **Cleaning:** drops leaky columns (NASA's own verdicts and flags), empty columns and rows with no core measurements; fills gaps with medians.
2. **Exploration:** distributions, Spearman correlation, and Mann-Whitney U tests with effect sizes.
3. **Modeling:** 12 physical features, a train/test split grouped by host star, a log transform for skewed features.
4. **Models:** logistic regression (baseline), random forest and gradient boosting.
5. **Analysis:** feature importance, feature-set test, light tuning.
6. **Predictions:** scores the 2,248 candidates.

## Results (test set)

| Model | F1 | ROC-AUC |
|---|---|---|
| Logistic regression | 0.79 | 0.93 |
| Random forest | 0.88 | 0.97 |
| Gradient boosting | 0.90 | 0.975 |

Gradient boosting was the final model. It rated 850 of the 2,248 candidates as likely planets and 1,398 as likely false positives.

## Limitations

- The candidates are harder cases than the labelled data the model was tested on, so the real accuracy on them is probably lower.
- Some candidates have none of the core measurements, so their scores should not be trusted.
- Predictions are probabilities, not confirmations.

## How to run

1. Download `cumulative.csv` from the source above.
2. Open the notebook in Google Colab or Jupyter.
3. Change the file path in the data-loading cell to where you saved the CSV.
4. Run all cells.

## Team

- [Areen Khawar](https://github.com/areenkhawar-spec)
- Ayesha Saria
- [Tehreem Ahmad](https://github.com/Tehreem-Ahmed)
- [Zainab Shaikh](https://github.com/zenab-s)
