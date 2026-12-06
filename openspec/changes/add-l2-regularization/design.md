# Design

## Context

The notebook currently has one input feature and a Ridge model, so its line plot cannot demonstrate feature selection. See `proposal.md` and `specs/linear-regression-demo/spec.md` for the motivation and required behavior.

## Goals / Non-Goals

**Goals:**
- Make the L1-vs-L2 difference visible on repeatable data with irrelevant features.
- Keep model comparison fair by using the same training and test rows.

**Non-Goals:**
- Automatically tune hyperparameters or claim one penalty is universally better.
- Turn the teaching notebook into a general modeling framework.

## Decisions

- Generate deterministic synthetic data with five features, two carrying signal and three irrelevant. This makes the intended sparse-selection behavior observable without external data.
- Scale features using a scaler fitted only on training data, applied within each model's pipeline. Regularization depends on feature scale, and fitting the scaler on training data avoids leakage from the test set.
- Keep separate `ridge_alpha` and `lasso_alpha` values. Ridge and Lasso use different penalty formulations, so identical numeric alpha values are not necessarily comparable.
- Use one fixed train/test split for both models and report MSE and R² for each.
- Replace the single-feature prediction line with a coefficient comparison chart. Label coefficients as standardized so the visualization is interpreted correctly.
- Choose a deterministic Lasso alpha that zeroes at least one irrelevant feature; describe the alpha values as illustrative rather than universally optimal.

## Risks / Trade-offs

- Lasso sparsity depends on alpha and noise → Use a fixed random seed and verify the chosen default produces visible zero coefficients.
- Standardized coefficients are not in the original feature units → Label the chart and explain that scaling is used for a fair penalty.
- MSE and R² may favor different models for one synthetic sample → Present both metrics and avoid claiming that either method always performs better.

## Migration Plan

No data migration or new dependency is required. Update the notebook in place; reverting the change restores the current one-feature Ridge example.
