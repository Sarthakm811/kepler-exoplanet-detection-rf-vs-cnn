# Kepler Exoplanet Detection: Random Forest vs 1D CNN

A small, reproducible study of exoplanet transit detection on Kepler light curves under severe class imbalance (42 planet hosts among 5,657 stars, 0.74%).

It compares a Random Forest with a small 1D CNN using repeated stratified cross-validation and PR-AUC, and shows why a single train/test split with 5 test planets can give the opposite ranking.

**Paper:** [add link or arXiv ID here]

## Key results

PR-AUC under stratified 5-fold cross-validation on all 5,657 stars, detrended with sigma = 50, averaged over 3 seeds (42, 7, 123). The random-guess level is 0.0074.

| Model | Mean PR-AUC | Std across seeds |
|---|---|---|
| Random Forest | 0.155 | 0.016 |
| CNN (full class weight) | 0.097 | 0.018 |

- The Random Forest scored higher in all three seeds, but fold-level variability is large, so treat this as a tendency and not a proven difference.
- On the single original train/test split (5 test planets), the ranking reverses: CNN 0.383, Random Forest 0.072.
- Detrending with sigma 30 to 50 gave a modest gain over normalization only. A wide window (sigma = 100) clearly hurt.

## Repository contents

| File | Description |
|---|---|
| `planet_final.ipynb` | Main notebook. Runs every experiment and produces all tables in the paper. |
| `requirements.txt` | Python dependencies. |
| `archive/` (optional) | Early exploratory notebook, **not used for the main results**. It used Gaussian smoothing and SMOTE, and its CNN validation split contained only synthetic planets. |

## Notebook structure

- **Part A:** preprocessing, a single-split comparison, and a first look at both models.
- **Part B:** stratified 5-fold cross-validation, repeated over 3 seeds. It also compares three class-weight settings for the CNN.
- **Part C:** preprocessing ablation (normalized only, and detrend with sigma 30, 50 and 100) using the Random Forest.
- **Part D:** final results table.

## Data

The dataset is not included. Download **Kepler Labelled Time Series Data** from Kaggle:

https://www.kaggle.com/keplersmachines/kepler-labelled-time-series-data

Place `exoTrain.csv` and `exoTest.csv` in the same folder as the notebook. Labels in the files are 1 (no planet) and 2 (planet). The notebook recodes them to 0 and 1.

## How to run

1. Create an environment (Python 3.11 was used) and install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Put the two CSV files next to `planet_final.ipynb`.
3. Open the notebook and choose **Restart & Run All**.

Expected run time is about 15 minutes on a CPU (no GPU needed). Most of it is the CNN cross-validation in Part B.

## Reproducibility

- Seeds: 42, 7 and 123. The seed changes both the cross-validation fold split and the model's initialization.
- Preprocessing (normalization and detrending) works on each star separately and does not use labels, so it cannot leak information between training and test data.
- Class weights are computed from the training part of each fold.
- Standard deviations are population standard deviations (NumPy default).
- Small differences in results are possible across TensorFlow versions and hardware, even with fixed seeds.

## Limitations

- Only 42 planet hosts, so fold-level variability is large.
- Data come mainly from one Kepler observing campaign. There is no external validation (for example on TESS).
- The detrending width (sigma = 50) was chosen on the same data used for evaluation.
- Neither model was tuned.
- Only 3 seeds and no formal significance test.

## Citation

If you use this work, please cite:

```
[Sarthak Mahajan]. [Evaluating a Random Forest and a 1D CNN for Exoplanet Transit Detection in Kepler Light Curves under Severe Class Imbalance]. [Venue or arXiv ID], [2026].
```

## License

[Choose a license, for example MIT, and add a LICENSE file.]
