# Project 02: Linear regression

**Time:** weeks 3-4

## Goal

Predict house prices with a straight line (then a plane, then a hyperplane). Implement gradient descent myself and understand *why* it works. This is the base for most of ML: logistic regression and neural networks are the same loop with a different model and loss.

## Concepts I'll learn

- Features (X) and labels (y); one sample = one row
- A model is a function with parameters: ŷ = w·x + b
- Loss function: Mean Squared Error (MSE). It measures how wrong the model is.
- Gradient descent: repeatedly nudge the parameters downhill on the loss
- Learning rate: step size. Too small means slow; too big means it diverges.
- Feature scaling (standardization) and why gradient descent needs it
- Train/test split: measure on data the model hasn't seen
- R² (coefficient of determination): how much better than predicting the mean

## Math involved

- **Derivatives:** slope of a function at a point
- **Partial derivatives (∂):** slope with respect to one variable while holding the others fixed
- **Gradient (∇):** the vector of all partial derivatives; it points uphill, so step the other way
- **Chain rule:** needed to differentiate MSE
- **Vectors and dot products:** w·x = w₁x₁ + w₂x₂ + … + wₙxₙ
- **Matrix form:** ŷ = Xw + b for all samples at once
- MSE = (1/n) Σ (yᵢ − ŷᵢ)²
- Gradients: ∂MSE/∂w = −(2/n) Xᵀ(y − ŷ), ∂MSE/∂b = −(2/n) Σ(y − ŷ). Derive these yourself with guidance before using them.
- R² = 1 − SS_res / SS_tot

## Dataset suggestion

- **California housing:** `sklearn.datasets.fetch_california_housing(as_frame=True)`. Clean, numeric, ~20k rows.
- Alternative: Kaggle "House Prices: Advanced Regression Techniques" (messier, more realistic).

Start with **one feature** (e.g. `MedInc`, median income) so you can plot the line, then use all features.

## Tasks

- [ ] Load data; pick one feature and the target; scatter plot them
- [ ] By hand on 3 points: guess w and b, compute ŷ, compute MSE
- [ ] Plot MSE as a function of w (fix b) and see the bowl shape
- [ ] Derive ∂MSE/∂w and ∂MSE/∂b on paper (ask for hints as needed)
- [ ] Train/test split (by hand with NumPy shuffling first, then `train_test_split`)
- [ ] **From scratch:** gradient descent, 1 feature
- [ ] Plot the fitted line over the scatter plot
- [ ] Plot loss vs iteration
- [ ] Learning-rate experiment: 3+ values (too low / good / too high) on one plot
- [ ] Standardize features; compare convergence with and without scaling
- [ ] **From scratch:** vectorized multi-feature version (no loops over features)
- [ ] **From scratch:** `r2_score`
- [ ] **Library:** sklearn comparison
- [ ] Walk through my code line by line and explain each one

## From scratch part

File: `linear_regression.py`. Suggested shape (I write the bodies):

- `predict(X, w, b)`
- `mse(y, y_hat)`
- `gradients(X, y, w, b)`: returns `(dw, db)`
- `fit(X, y, lr, n_iters)`: returns `w, b, loss_history`
- `r2_score(y, y_hat)`

Optionally wrap it in a `LinearRegressionGD` class with `fit` / `predict` to mirror sklearn's API.

## Library part

- `sklearn.linear_model.LinearRegression`: compare `coef_` and `intercept_` with my w and b
- `sklearn.metrics.mean_squared_error`, `r2_score`
- `sklearn.preprocessing.StandardScaler`
- Note: sklearn's `LinearRegression` solves it **directly** (least squares), not with gradient descent. Compare with `SGDRegressor` too.

## Done when

- [ ] My from-scratch coefficients, MSE, and R² roughly match sklearn's (same scaling on both)
- [ ] I can explain every line of my implementation
- [ ] I can explain what goes wrong with a too-high learning rate, with my plot as evidence

## Stretch goals

- Normal equation: w = (XᵀX)⁻¹Xᵀy. Implement it and compare with gradient descent.
- Mini-batch and stochastic gradient descent
- Polynomial features: fit a curve with "linear" regression
- Ridge (L2) regularization: add a penalty to the loss and update the gradient
- Residual plot: are the errors random or patterned?

## Book topics to look up

- **Theobald:** regression analysis / linear regression, gradient descent, splitting data
- **Müller & Guido:** supervised learning: linear models for regression (linear regression, ridge, lasso)
- **Burkov:** fundamental algorithms: linear regression; anatomy of a learning algorithm: gradient descent
- **Math:** derivatives, chain rule, partial derivatives, dot product
