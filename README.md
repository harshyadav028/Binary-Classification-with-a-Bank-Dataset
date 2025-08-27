# # Playground Series S5E8 — Tabular Binary Classification

**Project README**

---

## Project overview

This repository contains my end-to-end work for the **Kaggle Playground Series — Season 5 Episode 8** (tabular binary classification).
It includes data documentation, cleaning & preprocessing pipelines, encoding strategies, augmentation experiments, modeling notebooks, and the submission files I produced during the competition.

**Goal:** maximize the competition evaluation metric by building robust preprocessing, high-quality features, and stable ensembles.

---

### Model & Submissions
- Models: [Download here](https://drive.google.com/drive/folders/1uG53lD9gtR0420ieHiyrB_ewIGNK1oro?usp=sharing)
- Kaggle submissions: [Link](https://drive.google.com/drive/folders/1uG53lD9gtR0420ieHiyrB_ewIGNK1oro?usp=sharing)

## Results (submissions)

| Submission file                   |   Status |       Score |
| --------------------------------- | -------: | ----------: |
| `submission_aug_18__improved.csv` | Complete | **0.81697** |
| `submission_aug_18.csv`           | Complete |     0.81012 |
| `submission_aug_11_2.csv`         | Complete |     0.77703 |
| `submission_aug_10.csv`           | Complete |     0.77539 |

> **Best submission → `submission_aug_18__improved.csv` (0.81697).**

---

## Files & docs in this repo

Primary documentation and step guides you’ll find here:

* `DATASET.md` — dataset analysis, recommended preprocessing and feature engineering checklist.
* `DATA_CLEANING.md` — detailed cleaning steps (missing values, outliers, duplicates, leakage checks).
* `DATA_SPLITTING.md` — validation & splitting strategy (stratified K-fold, hold-out guidance).
* `COMPETITION.md` — competition overview, pipeline design, modeling & submission strategy.
* `models/` — Kaggle notebooks (EDA, preprocessing, training, inference).
* `submissions/` — final CSV submissions (listed above).

> If any of the above files are missing, check the repository root or the `docs/` folder — they are included as separate markdown docs for clarity.

---

## Short summary of the workflow / methodology

This is a concise, actionable sequence used to produce the top submission:

1. **Data inspection & cleaning**

   * Verify datatypes, nulls, duplicates.
   * Impute numerics with medians; categoricals with `"missing"` or dedicated indicator columns.
   * Cap extreme outliers and flag if needed.
   * Drop constant or useless columns and inspect for leakage.

2. **Date feature extraction**

   * Convert date fields to `year`, `month`, `day`, `dayofweek`, `is_weekend`, and other derived time features.

3. **Encoding strategy (hybrid)**

   * **Low-cardinality** categorical features → One-Hot Encoding (safe & pipeline-friendly).
   * **High-cardinality** categorical features → CatBoost / Target encoding (with CV or leave-one-out to avoid leakage).
   * Always fit encoders on the training folds only; transform validation/test with the fitted encoder and align columns.

4. **Feature engineering**

   * Ratio, difference, product interactions for numeric features.
   * Group aggregations and ranks (if group/ID columns exist).
   * Polynomial or log transforms where distributionally appropriate.

5. **Augmentation (careful, local experiments)**

   * Small Gaussian noise injection to numeric columns for robustness.
   * SMOTE for addressing class imbalance in some experiments (when imbalance was significant).
   * CTGAN used for limited experiments — validated carefully on CV.

6. **Validation**

   * Stratified K-Fold CV (5 or 10 folds) as the primary evaluation backbone.
   * Use hold-out set for final checks to avoid leaderboard overfitting.

7. **Modeling & ensembling**

   * Tree-based strong baselines: LightGBM, XGBoost, CatBoost.
   * Hyperparameter optimization with Optuna / Bayesian search.
   * Stacking/blending multiple seeds and algorithms to reduce variance.
   * Final model trained on full training data (after CV tuning) for submission.

8. **Submission**

   * Predictions averaged across best models/seeds.
   * Submission files placed in `submissions/`.

---

---

## Dependencies

Key packages used:

* `pandas`, `numpy`, `scikit-learn`
* `lightgbm`, `xgboost`, `catboost`
* `category_encoders` (OneHot / CatBoostEncoder / TargetEncoder)
* `optuna` (hyperparameter optimization)
* `imbalanced-learn` (SMOTE) — optional depending on your environment
* `sdv` or `ctgan` — for advanced GAN-based augmentation (optional)
* `matplotlib`, `seaborn` — visualization

> For exact versions, use `requirements.txt` in repo root.

---


## Suggested reading & docs

* `DATASET.md` — deep dive into dataset and feature ideas.
* `DATA_CLEANING.md` — step-by-step cleaning checklist used in experiments.
* `DATA_SPLITTING.md` — recommended validation strategies and why we chose them.
* `COMPETITION.md` — high-level competition plan and modeling rationale.

---

## Next steps (future work)

* Experiment with calibrated probability stacking on top of ensemble outputs.
* Explore more advanced synthetic generation (improved CTGAN training, conditional GANs).
* Expand ensembling diversity (neural tabular embeddings + trees stacked).

---

## Contact

If you’d like to discuss any part of the pipeline, reproduce results together, or want the notebooks restructured for a talk/demo, open an issue or reach out via the repo.

---

## License & acknowledgements

* Code and notebooks are provided under the repository license (`LICENSE` in repo).
* Thanks to the Kaggle community and published kernels that informed feature ideas and encoding strategies.

---

**Quick links**

* Kaggle competition: [https://www.kaggle.com/competitions/playground-series-s5e8](https://www.kaggle.com/competitions/playground-series-s5e8)
* Best submission: `submissions/submission_aug_18__improved.csv`

---
