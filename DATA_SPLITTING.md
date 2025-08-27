# DATA_SPLITTING.md

## 1. Separate Features and Target
- Identify the target column in your dataset.
- Split the dataset into features (X) and target (y).

---

## 2. Train-Test Split
- Split data into training and validation sets (typically 70–80% train, 20–30% validation).
- Ensure class balance using stratified splitting if the target is categorical.

---

## 3. Cross-Validation
- Use K-Fold Cross-Validation on the training set to reduce overfitting.
- Stratify folds if the target is imbalanced.
- Average metrics across folds for robust performance estimates.

---

## 4. Special Cases
- **Time-Series Data:** Use time-based splits instead of random splits.
- **Grouped Data:** Use group-aware splits to avoid leakage (e.g., users or regions).

---

## 5. Final Validation Strategy
1. Keep a hold-out validation set for final model evaluation.
2. Perform cross-validation on the training set for hyperparameter tuning.
3. Train the final model on the full training data after tuning.
4. Make predictions on the test set for submission.
