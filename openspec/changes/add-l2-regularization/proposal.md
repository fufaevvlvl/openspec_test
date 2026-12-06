# Proposal

## Why

The notebook currently demonstrates L2 regularization with Ridge, but its single feature cannot show L1's main teaching benefit: removing irrelevant features by driving their coefficients to zero. Comparing Ridge and Lasso on a deterministic multi-feature example will make the difference between L2 shrinkage and L1 sparsity visible.

## What Changes

- Expand the synthetic dataset to include several features, with only a subset carrying signal.
- Retain Ridge (L2) and add Lasso (L1), each with a configurable regularization strength.
- Compare both models on the same train/test split using test MSE, R², and a coefficient visualization.
- Explain that Ridge shrinks coefficients while Lasso can set irrelevant-feature coefficients to zero.

## Capabilities

### New Capabilities
- `linear-regression-demo`: A reproducible notebook comparison of L1 and L2 regularization, including Lasso's sparse coefficients.

### Modified Capabilities

## Impact

- `Linear_Regression.ipynb`: synthetic data, model setup, explanations, metrics, and coefficient visualization.
- No new package dependency is needed; the notebook already uses scikit-learn.
