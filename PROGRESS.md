# PROGRESS

## Current position

| | |
|---|---|
| **Phase** | Phase 0: Setup and Python refresh |
| **Project** | `00-setup` |
| **Next task** | Write the 2 comprehension exercises yourself (list of word lengths; filtered dict), then slicing predictions |
| **Last session** | 2026-12-04 |

---

## Roadmap (~16 weeks, 1-2 hrs/day)

A project is **done** only when both the from-scratch and library parts are finished and its "Done when" criteria are met (see `CLAUDE.md`, Rule 3).

### Phase 0: Setup and Python refresh (week 1, first few days), [`00-setup`](00-setup/README.md)

- [x] Create venv in `.venv/`, install `requirements.txt`
- [x] Launch Jupyter and run a first cell
- [x] Python refresh: dynamic typing and duck typing (vs Go/Java static types)
- [ ] Python refresh: lists, dicts, tuples, sets
- [ ] Python refresh: list/dict comprehensions
- [ ] Python refresh: slicing (including negative indices and steps)
- [ ] Python refresh: functions as objects, lambdas, `*args` / `**kwargs`
- [ ] Python refresh: classes, `__init__`, `self`, dunder methods
- [ ] NumPy: creating arrays, `dtype`, `shape`, `reshape`
- [ ] NumPy: indexing, slicing, boolean masks
- [ ] NumPy: broadcasting rules
- [ ] NumPy: vectorized ops vs Python loops (time both, explain why vectorization is faster)
- [ ] NumPy: aggregations along axes (`sum`, `mean` with `axis=`)

### Project 01: Data exploration (weeks 1-2), [`01-data-exploration`](01-data-exploration/README.md)

- [ ] Download dataset (Titanic or housing) into `data/`
- [ ] Load with pandas; inspect `head`, `info`, `describe`, `dtypes`
- [ ] Find and handle missing values (drop vs fill; justify the choice)
- [ ] Plot histograms of numeric columns; describe the shapes (skew, peaks)
- [ ] Compare mean vs median per column; explain where they differ and why
- [ ] Compute variance and standard deviation; explain what they mean in the data's units
- [ ] Compute a correlation matrix and plot a heatmap
- [ ] Scatter plots of the most correlated pairs
- [ ] Detect outliers (box plots, IQR rule)
- [ ] **From scratch:** mean, variance, std, correlation in NumPy (`stats_from_scratch.py`)
- [ ] **Compare:** my functions vs pandas/NumPy built-ins (match to ~1e-9)
- [ ] Write a short data summary in the project README, backed by plots and numbers

### Project 02: Linear regression (weeks 3-4), [`02-linear-regression`](02-linear-regression/README.md)

- [ ] Load the housing dataset; pick features (X) and label (y)
- [ ] Understand the model as a function: ŷ = w·x + b
- [ ] Compute MSE by hand on 3 points, then in NumPy
- [ ] Derive the gradient of MSE with respect to w and b (with guidance)
- [ ] Train/test split
- [ ] **From scratch:** gradient descent for one feature (`linear_regression.py`)
- [ ] **From scratch:** extend to multiple features using vectors and dot products
- [ ] Plot loss vs iterations
- [ ] Experiment with learning rates: too low, good, too high (plot all three)
- [ ] Feature scaling: see what happens to gradient descent with and without it
- [ ] Compute R² myself
- [ ] **Library:** sklearn `LinearRegression`; compare coefficients, MSE, and R² with mine
- [ ] Explain every line of my implementation out loud (or in writing)

### Project 03: Naive Bayes spam filter (weeks 5-6), [`03-naive-bayes`](03-naive-bayes/README.md)

- [ ] Download SMS Spam Collection into `data/`; explore class balance
- [ ] Work through Bayes' theorem by hand on a tiny spam example
- [ ] Tokenize messages (lowercase, split, strip punctuation)
- [ ] Build vocabulary and bag-of-words counts
- [ ] Compute priors P(spam), P(ham)
- [ ] Compute likelihoods P(word | class)
- [ ] Add Laplace smoothing; explain what breaks without it
- [ ] Switch to log-probabilities; explain why (underflow)
- [ ] **From scratch:** full classifier with `fit` / `predict` (`naive_bayes.py`)
- [ ] Evaluate on a test set (accuracy, plus look at misclassified messages)
- [ ] **Library:** `CountVectorizer` + `MultinomialNB`; compare accuracy and predictions
- [ ] Classify messages I type myself
- [ ] Explain why it's called "naive"

### Project 04: Logistic regression and evaluation (weeks 7-8), [`04-logistic-regression`](04-logistic-regression/README.md)

- [ ] Load Titanic; prepare features (encode categoricals, handle missing values)
- [ ] Understand classification vs regression; why linear regression is a bad classifier
- [ ] Sigmoid: compute by hand for a few inputs, plot it
- [ ] Log loss / cross-entropy: compute by hand for confident-right vs confident-wrong predictions
- [ ] Derive (with guidance) the gradient of log loss
- [ ] **From scratch:** logistic regression with gradient descent (`logistic_regression.py`)
- [ ] Plot the decision boundary for 2 features
- [ ] **From scratch:** confusion matrix, accuracy, precision, recall, F1 (`metrics.py`)
- [ ] Demonstrate how accuracy lies on an imbalanced dataset
- [ ] Vary the decision threshold; watch precision and recall trade off
- [ ] **Library:** `LogisticRegression` + `classification_report` + `confusion_matrix`; compare with mine
- [ ] Explain when to prefer precision over recall (and vice versa) with real examples

### Project 05: K-means clustering (weeks 9-10), [`05-kmeans`](05-kmeans/README.md)

- [ ] Load mall customers dataset (or generate a 2D dataset)
- [ ] Understand unsupervised vs supervised learning
- [ ] Euclidean distance and vector norms by hand, then in NumPy
- [ ] **From scratch:** k-means (init, assign, update, repeat until converged) (`kmeans.py`)
- [ ] Visualize centroids moving at each iteration
- [ ] Try different random initializations; observe different results
- [ ] Elbow method for choosing k
- [ ] Feature scaling: cluster with and without it, compare
- [ ] PCA intuition (variance, projection); use PCA to plot higher-dimensional data in 2D
- [ ] **Library:** sklearn `KMeans` and `PCA`; compare clusters and inertia with mine
- [ ] Show a case where k-means fails (e.g. moons or rings) and explain why
- [ ] Image color compression with k-means (fun extension)

### Project 06: Decision trees, random forests, and the art of not fooling yourself (weeks 11-12), [`06-trees-and-validation`](06-trees-and-validation/README.md)

- [ ] Compute entropy and Gini impurity by hand for a small split
- [ ] Compute information gain by hand
- [ ] **From scratch:** depth-limited decision tree classifier (`decision_tree.py`)
- [ ] Compare my tree vs sklearn `DecisionTreeClassifier` on the same data
- [ ] Plot train vs test accuracy as `max_depth` increases; mark under- and overfitting
- [ ] Explain the bias-variance tradeoff using that plot
- [ ] Cross-validation with `cross_val_score`; explain why one train/test split isn't enough
- [ ] Hyperparameter tuning with `GridSearchCV`
- [ ] Random forest: understand bagging and feature randomness; compare vs single tree
- [ ] Feature importance: plot and interpret
- [ ] Data leakage: create a leaky feature on purpose, see the fake-good score, then fix it

### Project 07: Capstone (weeks 13-16), [`07-capstone`](07-capstone/README.md)

- [ ] Pick a dataset I personally care about
- [ ] Write down the question and how success will be measured
- [ ] Clean the data
- [ ] Exploratory analysis with plots
- [ ] Feature engineering
- [ ] Baseline model (dumbest reasonable model)
- [ ] Try at least 3 models
- [ ] Honest evaluation with cross-validation (no test-set peeking)
- [ ] Error analysis: look at what the model gets wrong and why
- [ ] Save the best model
- [ ] Serve it with a small prediction API (Python, or a Go service calling it)
- [ ] Write-up in the project README, in my own words

---

## Math track (parallel throughout)

The project column shows where each topic is first used.

### Probability

| Done | Topic | Used in |
|---|---|---|
| [ ] | Basics: sample space, events, probability rules | 03 |
| [ ] | Conditional probability P(A\|B) | 03 |
| [ ] | Bayes' theorem | 03 |
| [ ] | Independence (and why Naive Bayes assumes it) | 03 |
| [ ] | Random variables, expectation | 01, 02 |
| [ ] | Normal distribution | 01 |
| [ ] | Binomial / Bernoulli distribution | 04 |

### Statistics

| Done | Topic | Used in |
|---|---|---|
| [ ] | Descriptive stats: mean, median, mode, variance, std | 01 |
| [ ] | Quartiles, IQR, outliers | 01 |
| [ ] | Correlation (Pearson) | 01 |
| [ ] | Correlation vs causation | 01, 07 |
| [ ] | Sampling, train/test as a sample | 02, 06 |
| [ ] | Hypothesis testing basics | 07 |

### Linear algebra

| Done | Topic | Used in |
|---|---|---|
| [ ] | Vectors | 02 |
| [ ] | Dot product | 02 |
| [ ] | Matrices, matrix multiplication | 02 |
| [ ] | Transpose | 02 |
| [ ] | Norms ‖x‖ and Euclidean distance | 05 |
| [ ] | Projection | 05 |
| [ ] | Eigenvectors intuition (for PCA) | 05 |

### Calculus

| Done | Topic | Used in |
|---|---|---|
| [ ] | Derivatives (slope intuition) | 02 |
| [ ] | Chain rule | 02, 04 |
| [ ] | Partial derivatives ∂ | 02 |
| [ ] | Gradients ∇ | 02, 04 |
| [ ] | Logarithms and exponentials | 03, 04 |
| [ ] | Entropy and information (log-based) | 06 |

---

## Next (after this roadmap, not detailed yet)

- Neural networks from scratch (forward pass, backpropagation)
- PyTorch
- Andrej Karpathy's *Neural Networks: Zero to Hero*
- Transformers, and building a tiny GPT
- AI engineering: embeddings, RAG built without frameworks first, evals
- MLOps throughout
