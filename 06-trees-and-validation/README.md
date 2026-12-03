# Project 06: Decision trees, random forests, and the art of not fooling yourself

**Time:** weeks 11-12

## Goal

Build a decision tree from scratch, then use it to understand overfitting, the bias-variance tradeoff, cross-validation, and data leakage: the habits that separate real results from fake ones. Then see how random forests fix a single tree's weaknesses.

## Concepts I'll learn

- Decision trees: a sequence of yes/no questions (like nested `if` statements learned from data)
- Impurity: Gini and entropy. How mixed is a group?
- Information gain: how much a split reduces impurity
- Recursive tree building (compare: building a tree data structure recursively in Go)
- Overfitting vs underfitting
- **Bias-variance tradeoff**
- Cross-validation (k-fold): many train/test splits instead of one lucky one
- Hyperparameter tuning: `max_depth`, `min_samples_leaf`; grid search
- Ensembles: many weak, diverse models voting
- Random forests: bagging (bootstrap samples) + random feature subsets
- Feature importance
- **Data leakage:** information from the answer sneaking into the features

## Math involved

- Entropy: H = − Σ pᵢ log₂(pᵢ), measured in bits of uncertainty
- Gini impurity: G = 1 − Σ pᵢ²
- Information gain = H(parent) − weighted average of H(children)
- Connects back to probability: pᵢ is the class proportion in a node
- Bootstrap sampling: sampling with replacement
- Why averaging many noisy models reduces variance

## Dataset suggestion

- **Titanic** again (reuse your Project 04 cleaning), which makes it easy to compare with logistic regression
- Or a new tabular dataset, e.g. **Adult Income** (UCI, "Census Income") or **Heart Disease** (UCI)

## Tasks

- [ ] On paper: 10 samples, 2 candidate splits; compute entropy, Gini, and information gain for each
- [ ] **From scratch:** `entropy`, `gini`, `information_gain`
- [ ] **From scratch:** find the best split for one feature, then across all features
- [ ] **From scratch:** recursive, depth-limited tree with `fit` / `predict`
- [ ] Compare my tree with `DecisionTreeClassifier(max_depth=same)` on the same split
- [ ] Visualize a tree with `sklearn.tree.plot_tree`; read it like code
- [ ] **Overfitting plot:** train and test accuracy vs `max_depth` 1…20
- [ ] Mark the underfitting zone, the sweet spot, and the overfitting zone; explain with bias-variance
- [ ] `cross_val_score` with 5 folds; compare the spread of scores with a single split
- [ ] `GridSearchCV` over depth and min samples per leaf
- [ ] Random forest vs single tree, compared with cross-validation
- [ ] Plot feature importances; do they make sense?
- [ ] **Leakage experiment:** add a feature derived from the label (or scale before splitting); see the fake score; fix it with a `Pipeline`

## From scratch part

File: `decision_tree.py`.

- `entropy(y)`, `gini(y)`
- `information_gain(y, left_mask)`
- `best_split(X, y)`: returns `(feature_index, threshold, gain)`
- `class Node`: a leaf (prediction) or an internal node (feature, threshold, left, right)
- `class DecisionTree:` with `fit(X, y)` (recursive, stops at `max_depth` or pure node) and `predict(X)`

Numeric features only is fine; one-hot encode categoricals first.

## Library part

- `sklearn.tree.DecisionTreeClassifier`, `plot_tree`
- `sklearn.ensemble.RandomForestClassifier`, `feature_importances_`
- `sklearn.model_selection.cross_val_score`, `GridSearchCV`, `KFold`
- `sklearn.pipeline.Pipeline` (for leakage-safe preprocessing)

## Done when

- [ ] My tree's accuracy is close to sklearn's at the same max depth
- [ ] I can **show overfitting on a plot** (train vs test score as depth increases) and explain it using bias and variance
- [ ] I can explain why cross-validation gives a more honest estimate than a single split
- [ ] I can describe one way leakage happens and how to prevent it

## Stretch goals

- Regression tree (split on variance reduction instead of entropy)
- Random forest from scratch using my tree + bootstrap + random feature subsets
- Gradient boosting intuition; try `HistGradientBoostingClassifier`
- Learning curves: score vs training set size

## Book topics to look up

- **Theobald:** decision trees, bias and variance, ensemble modeling (bagging, random forests, boosting), cross-validation
- **Müller & Guido:** supervised learning: decision trees, ensembles of decision trees (random forests, gradient boosting), generalization/overfitting/underfitting; model evaluation and improvement: cross-validation, grid search; algorithm chains and pipelines (information leakage)
- **Burkov:** fundamental algorithms: decision tree learning; basic practice: underfitting and overfitting, regularization, hyperparameter tuning, cross-validation; ensemble learning (random forest, gradient boosting)
- **Math:** logarithms, entropy, probability of class proportions
