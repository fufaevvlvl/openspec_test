# Proposal

## Why

The regression notebook should demonstrate L2 regularization so readers can see how a penalty on large coefficients changes model fitting. The current notebook already uses Ridge with a configurable `alpha`; this change records that behavior as the example's intended contract and verifies it runs.

## What Changes

- Use scikit-learn's Ridge model to apply L2 regularization.
- Keep the regularization strength visible as a configurable `alpha` value and explain its effect.
- Keep test-set metrics and the prediction plot tied to the regularized model.

## Capabilities

### New Capabilities
- `linear-regression-demo`: A reproducible notebook example of linear regression with configurable L2 regularization.

### Modified Capabilities

## Impact

- `Linear_Regression.ipynb`: model setup, explanatory text, metrics, and visualization.
- No new package dependency is needed; the notebook already uses scikit-learn.
