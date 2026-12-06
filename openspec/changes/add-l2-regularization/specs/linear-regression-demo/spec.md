# Spec Delta

## Purpose

Defines the expected behavior of the notebook's linear-regression example, including a configurable L2 penalty and evaluation of the resulting model.

## ADDED Requirements

### Requirement: Notebook applies configurable L2 regularization
The notebook SHALL train a linear regression model with an L2 penalty controlled by a positive `alpha` value, defaulting to 1.0.

#### Scenario: Run with the default strength
- **WHEN** the notebook is run without changing `alpha`
- **THEN** the fitted model uses L2 regularization with `alpha` equal to 1.0

#### Scenario: Change the regularization strength
- **WHEN** the user changes `alpha` to another positive value and reruns the notebook
- **THEN** the fitted model and its predictions use the updated regularization strength

### Requirement: Notebook explains the regularization strength
The notebook SHALL explain that increasing `alpha` increases the penalty on large coefficients and the resulting coefficient shrinkage.

#### Scenario: Read the model setup
- **WHEN** the user reviews the model setup
- **THEN** the role of `alpha` and the effect of increasing it are explained

### Requirement: Notebook evaluates the regularized model
The notebook SHALL calculate test-set error metrics and display predictions from the L2-regularized model.

#### Scenario: Review model results
- **WHEN** the notebook finishes running
- **THEN** it reports MSE and R² for the regularized model and displays that model's prediction line with the data
