# ML from scratch: personal learning repo

My personal repo for learning classical machine learning and the math behind it, by implementing every core algorithm myself. It's a learning log, not a product.

- **Tracker:** [PROGRESS.md](PROGRESS.md)
- **Journal:** [LEARNINGS.md](LEARNINGS.md)
- **Rules for Claude in this repo:** [CLAUDE.md](CLAUDE.md)

## Roadmap (~16 weeks, 1-2 hrs/day)

| # | Folder | Topic | Weeks |
|---|---|---|---|
| 0 | [00-setup](00-setup/README.md) | Environment, Python refresh, NumPy basics | 1 (first days) |
| 1 | [01-data-exploration](01-data-exploration/README.md) | pandas, descriptive statistics, plots | 1-2 |
| 2 | [02-linear-regression](02-linear-regression/README.md) | MSE, gradient descent, R² | 3-4 |
| 3 | [03-naive-bayes](03-naive-bayes/README.md) | Bayes' theorem, spam filter | 5-6 |
| 4 | [04-logistic-regression](04-logistic-regression/README.md) | Sigmoid, log loss, precision/recall | 7-8 |
| 5 | [05-kmeans](05-kmeans/README.md) | Clustering, distance, PCA intuition | 9-10 |
| 6 | [06-trees-and-validation](06-trees-and-validation/README.md) | Trees, forests, overfitting, cross-validation | 11-12 |
| 7 | [07-capstone](07-capstone/README.md) | End-to-end project + prediction API | 13-16 |

A math track (probability, statistics, linear algebra, calculus) runs alongside, and each topic is tied to the project that uses it. See [PROGRESS.md](PROGRESS.md).

**After this:** neural networks from scratch → PyTorch → Karpathy's *Zero to Hero* → transformers / tiny GPT → AI engineering (embeddings, RAG, evals), with MLOps throughout.

## The from-scratch rule

For every algorithm:

1. **Implement it from scratch in NumPy** first.
2. **Then use the scikit-learn version** and compare the results.

A project isn't done until both steps are finished.

## Setup

Requires Python 3.10+.

```bash
# On Ubuntu/Debian, if venv isn't available yet:
#   sudo apt install python3-venv

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

jupyter notebook   # or: jupyter lab (pip install jupyterlab)
```

In VS Code, select `.venv/bin/python` as the interpreter / notebook kernel.

## Conventions

- Notebooks (`.ipynb`) for exploration; plain `.py` files for from-scratch implementations.
- Each project keeps datasets in its own `data/` folder. These are git-ignored, so download them again on a new machine (each project README says where to get them).
