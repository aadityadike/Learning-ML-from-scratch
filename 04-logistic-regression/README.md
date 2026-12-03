# Project 04: Logistic regression and evaluation

**Time:** weeks 7-8

## Goal

Predict Titanic survival with logistic regression built from scratch, then learn to **evaluate classifiers honestly**. A model that's "95% accurate" can be useless, and this project shows why.

## Concepts I'll learn

- Classification vs regression; why a straight line is a bad classifier
- Sigmoid: squashes any number into (0, 1), read as a probability
- Decision boundary: where the predicted probability = 0.5 (a line in 2D)
- Log loss / binary cross-entropy: punishes confident wrong answers heavily
- Gradient descent again (same loop as Project 02, different model and loss)
- **Confusion matrix:** TP, FP, TN, FN
- **Accuracy, precision, recall, F1**
- Class imbalance: why accuracy can lie
- Decision threshold: moving it trades precision against recall
- Encoding categorical features (one-hot) and handling missing values

## Math involved

- Sigmoid: σ(z) = 1 / (1 + e⁻ᶻ)
- Model: ŷ = σ(w·x + b)
- Logarithms: why log(0.01) is a big negative number, and how logs turn products into sums
- Log loss: L = −(1/n) Σ [ yᵢ log(ŷᵢ) + (1 − yᵢ) log(1 − ŷᵢ) ]
- Derivative of sigmoid: σ'(z) = σ(z)(1 − σ(z))
- Gradient of log loss: ∂L/∂w = (1/n) Xᵀ(ŷ − y). Derive it with the chain rule (with guidance); it looks almost identical to linear regression's gradient.
- Precision = TP / (TP + FP); Recall = TP / (TP + FN); F1 = 2·P·R / (P + R)
- Bernoulli distribution: each survival is a yes/no outcome with probability ŷ

## Dataset suggestion

- **Titanic:** `sns.load_dataset("titanic")` or Kaggle. Reuse the cleaning from Project 01.
- For the "accuracy lies" demo: make an imbalanced set with `sklearn.datasets.make_classification(weights=[0.95, 0.05])`, or use Kaggle's "Credit Card Fraud Detection".

## Tasks

- [ ] Prepare features: pick columns, fill missing `age`, one-hot encode `sex`/`embarked`/`class`, scale numerics
- [ ] Try linear regression on survival (0/1) and see why its outputs make no sense
- [ ] Sigmoid by hand for z = −2, 0, 2; plot it
- [ ] Log loss by hand: y = 1 with ŷ = 0.9 vs ŷ = 0.1
- [ ] Derive the gradient (hint ladder available)
- [ ] **From scratch:** logistic regression with gradient descent; plot the loss curve
- [ ] Train on 2 features; plot the decision boundary over a scatter plot
- [ ] Train on all features; evaluate on the test set
- [ ] **From scratch:** confusion matrix and metrics
- [ ] Accuracy-lies demo: a model that always predicts the majority class on an imbalanced set
- [ ] Threshold sweep: plot precision and recall vs threshold
- [ ] **Library:** sklearn comparison
- [ ] Write 2 real-world examples: one where precision matters more, one where recall matters more

## From scratch part

Files: `logistic_regression.py` and `metrics.py`.

`logistic_regression.py`:
- `sigmoid(z)`
- `predict_proba(X, w, b)`
- `log_loss(y, y_hat)`: clip ŷ to avoid log(0)
- `fit(X, y, lr, n_iters)`: returns `w, b, loss_history`
- `predict(X, w, b, threshold=0.5)`

`metrics.py`:
- `confusion_matrix(y_true, y_pred)`
- `accuracy`, `precision`, `recall`, `f1`

## Library part

- `sklearn.linear_model.LogisticRegression`: compare coefficients (note: sklearn adds L2 regularization by default; use `penalty=None` or a large `C` for a fair comparison)
- `sklearn.metrics.classification_report`, `confusion_matrix`, `ConfusionMatrixDisplay`
- `sklearn.metrics.precision_recall_curve`

## Done when

- [ ] My model's accuracy and coefficients roughly match sklearn's (unregularized)
- [ ] My metrics match `classification_report` exactly
- [ ] I can explain **when to prefer precision over recall** (and the reverse) with a real example

## Stretch goals

- ROC curve and AUC, computed myself, then with `roc_curve`
- L2 regularization in my implementation
- Multiclass: one-vs-rest or softmax on the Iris dataset
- Calibration: when the model says 70%, is it right 70% of the time?

## Book topics to look up

- **Theobald:** logistic regression; confusion matrix / model evaluation
- **Müller & Guido:** linear models for classification; model evaluation and improvement: evaluation metrics, imbalanced datasets, confusion matrices, precision-recall curves, ROC; representing data: one-hot encoding
- **Burkov:** fundamental algorithms: logistic regression; basic practice: model performance assessment (confusion matrix, precision/recall, accuracy, ROC/AUC), one-hot encoding
- **Math:** exponentials and logarithms, chain rule
