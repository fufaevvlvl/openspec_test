# Tasks

## 1. Create a Reproducible Sparse Dataset

- [ ] 1.1 Generate deterministic data with five features, two informative and three irrelevant; run the data cell and verify the expected feature count and signal pattern.

## 2. Compare L1 and L2 Models

- [ ] 2.1 Scale features within training-only pipelines and fit Ridge and Lasso with separate configurable strengths on the same split; verify at least one irrelevant Lasso coefficient is zero and document the difference between shrinkage and sparsity.

## 3. Present the Comparison

- [ ] 3.1 Report test MSE and R² for both models and plot their standardized coefficients; run the full notebook and verify both models appear and zero-valued Lasso coefficients are visible.
