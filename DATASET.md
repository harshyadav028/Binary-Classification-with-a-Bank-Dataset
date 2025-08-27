# DATASET.md
## Structured Tabular Dataset - Binary Classification (750k Rows)  
**Goal:** Achieve significant model performance improvement via systematic data preprocessing, feature engineering, augmentation, and modeling.

---

## 1. Data Understanding & Cleaning
- [ ] Inspect shape, columns, datatypes.
- [ ] Check and impute missing values:
  - Numeric → median/mean/KNN imputation.
  - Categorical → mode or "missing" category.
- [ ] Check target class distribution (imbalance?).
- [ ] Remove duplicate rows.
- [ ] Detect & handle outliers (cap, transform, or model them separately).

---

## 2. Exploratory Data Analysis (EDA)
- [ ] Plot numeric feature distributions.
- [ ] Examine categorical feature frequencies.
- [ ] Correlation analysis:
  - Pearson/Spearman for numeric.
  - Cramér's V for categorical.
- [ ] Target relationship plots.
- [ ] Quick LightGBM feature importance to guide engineering.

---

## 3. Feature Engineering
### 3.1 Basic Transformations
- [ ] Scaling: StandardScaler or MinMaxScaler.
- [ ] Log transform skewed numeric features.
- [ ] Binning continuous features into discrete intervals.

### 3.2 Categorical Encoding
- [ ] Low-cardinality → One-Hot Encoding.
- [ ] High-cardinality → Target Encoding / Leave-One-Out Encoding / CatBoost Encoding.

### 3.3 Interaction Features
- [ ] Create `f1 * f2`, `f1 / f2`, `f1 - f2`, etc.
- [ ] Select important interactions only.

### 3.4 Group-Based Features
- [ ] Aggregations (mean, sum, std, min, max) by group ID.
- [ ] Rank encoding inside group.

### 3.5 Datetime Features (if applicable)
- [ ] Extract: year, month, day, weekday, hour.
- [ ] Create weekend flags, season, days since event.

---

## 4. Data Augmentation (Tabular)
- [ ] Apply SMOTE / Borderline-SMOTE / SMOTENC for class imbalance.
- [ ] Noise injection: small random perturbations to numeric features.
- [ ] Mixup augmentation: weighted blending of samples.

---

## 5. Data Splitting & Validation
- [ ] Use Stratified K-Fold (5 or 10 folds) for binary classification.
- [ ] Optionally use StratifiedShuffleSplit for large datasets.
- [ ] Check for data leakage (time-based, ID-based).

---

## 6. Model Selection & Ensembling
- [ ] Test LightGBM, CatBoost, XGBoost.
- [ ] For CatBoost: use native categorical handling.
- [ ] Ensemble:
  - Blend multiple algorithms.
  - Stack with Logistic Regression or LightGBM as meta-model.

---

## 7. Hyperparameter Tuning
- [ ] Use Optuna / Bayesian Optimization.
- [ ] Tune:
  - `num_leaves`, `max_depth`, `min_child_samples`
  - `learning_rate`
  - `colsample_bytree`, `subsample`
  - `max_bin` (LightGBM specific)

---

## 8. Regularization & Overfitting Prevention
- [ ] Drop low-importance features.
- [ ] Feature selection with SHAP / permutation importance.
- [ ] Use feature_fraction & bagging_fraction in boosting.
- [ ] Early stopping with validation set.

---

## 9. Advanced Feature Creation
- [ ] Embedding categorical variables via neural nets.
- [ ] Dimensionality reduction: PCA / UMAP.
- [ ] Autoencoder-generated features.

---

## 10. Final Submission Strategy
- [ ] Retrain best model on full dataset with tuned params.
- [ ] Blend multiple seeds/models for stability.
- [ ] Track public vs private LB scores to avoid leaderboard overfitting.

---

**Note:** In tabular competitions, ~70% of gains come from data preprocessing and feature engineering. Prioritize EDA and creative feature design.
