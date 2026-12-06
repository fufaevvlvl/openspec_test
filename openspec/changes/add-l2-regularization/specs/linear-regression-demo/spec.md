# Spec Delta

## Purpose

Defines the expected behavior of the notebook's regularization comparison, including reproducible data with irrelevant features and evaluation of L1 and L2 models.

## ADDED Requirements

### Requirement: Notebook uses data with informative and irrelevant features
The notebook SHALL generate deterministic multi-feature data in which only a subset of features contributes signal, so sparse coefficient selection can be observed.

#### Scenario: Generate the teaching dataset
- **WHEN** the notebook is run with its default random seed
- **THEN** it produces repeatable data with multiple informative and irrelevant features

### Requirement: Notebook applies configurable L2 regularization
The notebook SHALL train a Ridge model with an L2 penalty controlled by a positive `ridge_alpha` value, defaulting to 1.0.

#### Scenario: Run with the default Ridge strength
- **WHEN** the notebook is run without changing `ridge_alpha`
- **THEN** the Ridge model uses L2 regularization with `ridge_alpha` equal to 1.0

#### Scenario: Change the Ridge strength
- **WHEN** the user changes `ridge_alpha` to another positive value and reruns the notebook
- **THEN** the Ridge model uses the updated regularization strength

### Requirement: Notebook applies configurable L1 regularization
The notebook SHALL train a Lasso model with an L1 penalty controlled by a positive `lasso_alpha` value.

#### Scenario: Run with the configured Lasso strength
- **WHEN** the notebook is run with its configured `lasso_alpha`
- **THEN** the Lasso model uses L1 regularization and sets at least one irrelevant feature's coefficient to zero

#### Scenario: Change the Lasso strength
- **WHEN** the user changes `lasso_alpha` to another positive value and reruns the notebook
- **THEN** the Lasso model uses the updated regularization strength

### Requirement: Notebook explains the difference between L1 and L2
The notebook SHALL explain that L2 regularization shrinks coefficients while L1 regularization can set coefficients to exactly zero.

#### Scenario: Review the model comparison
- **WHEN** the user reviews the model setup or results
- **THEN** the notebook explains coefficient shrinkage for Ridge and sparse selection for Lasso

### Requirement: Notebook compares both models on the same evaluation data
The notebook SHALL evaluate Ridge and Lasso using the same train/test split and report test MSE and R² for each.

#### Scenario: Review model metrics
- **WHEN** both models finish fitting
- **THEN** the notebook reports MSE and R² for both models on the same test set

### Requirement: Notebook visualizes coefficient sparsity
The notebook SHALL display the fitted coefficients for both models in a way that makes Lasso's zero coefficients visible.

#### Scenario: Compare fitted coefficients
- **WHEN** the notebook finishes running
- **THEN** the coefficient visualization includes both models and shows zero-valued Lasso coefficients for irrelevant features
