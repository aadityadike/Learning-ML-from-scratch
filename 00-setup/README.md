# Phase 0: Setup and Python refresh

**Time:** week 1, first few days (about 3-4 sessions)

## Goal

Get a working environment, then refresh Python, focusing on **what differs from Go and Java**. Learn enough NumPy to understand why ML code is written with arrays and not loops.

## Concepts I'll learn

- Virtual environments (compare: Go modules / `go.mod`, Maven/Gradle project deps)
- Jupyter notebooks: cells, kernel, execution order (and why out-of-order runs cause confusing bugs)
- **Dynamic typing and duck typing:** no compiler checks types; "if it has `.fit()`, it's an estimator" (compare: Go's implicit interfaces)
- **Collections:** `list` (like a Go slice), `dict` (like a Go map), `tuple` (immutable), `set`
- **Comprehensions:** `[x*2 for x in xs if x > 0]`, which replaces many `for` loops
- **Slicing:** `xs[1:4]`, `xs[-1]`, `xs[::2]`, `xs[::-1]`
- **Functions as objects:** passing functions around, `lambda`, default args, `*args` / `**kwargs`
- **Classes:** `__init__`, `self`, no access modifiers, dunder methods like `__repr__` and `__len__`
- **NumPy:** `ndarray`, `dtype`, `shape`, `reshape`, indexing, boolean masks, broadcasting, `axis=` in aggregations
- **Vectorization:** why `a * b` on arrays is 10-100x faster than a Python loop (contiguous memory, C loops, SIMD; compare with a tight Go loop over a slice)

## Math involved

Light: element-wise operations, sums, and seeing a 2D array as a table of rows (samples) × columns (features). This "rows = samples, columns = features" convention is used everywhere later.

## Dataset suggestion

None needed. Use small arrays you make yourself, plus `np.random.default_rng(42)` for random data.

## Tasks

- [ ] Create venv: `python3 -m venv .venv && source .venv/bin/activate`
- [ ] `pip install -r requirements.txt`
- [ ] Launch Jupyter (or use VS Code notebooks with the `.venv` kernel); run `import numpy, pandas, sklearn` and print versions
- [ ] Notebook `python_refresh.ipynb`: write small examples of each Python concept above. For each one, write a one-line comment on how Go/Java would do it.
- [ ] Rewrite 3 loops as comprehensions (list, dict, filtered)
- [ ] Write a tiny class (e.g. `Counter` with `add()` and `__repr__`)
- [ ] Notebook `numpy_basics.ipynb`: create arrays, check `shape`/`dtype`, reshape a 12-element array into 3×4 and 4×3
- [ ] Index and slice a 2D array: a row, a column, a sub-block, rows matching a boolean mask
- [ ] Broadcasting: add a shape `(3,)` vector to a `(4, 3)` matrix. Predict the result **before** running it.
- [ ] Compute column means of a matrix with `axis=0`, row means with `axis=1`
- [ ] Vectorization experiment: sum of squares of 1,000,000 numbers using (a) a Python loop, (b) NumPy. Time both with `%timeit`. Write down the speedup and why.

## From scratch part

Write `my_mean(xs)` and `my_dot(a, b)` with plain Python loops, then compare speed and results with `np.mean` and `np.dot`. Warm-up for the from-scratch rule.

## Library part

Use the NumPy built-ins and confirm they match your loop versions.

## Done when

- [ ] I can explain broadcasting with an example I predict correctly before running it
- [ ] I can explain why vectorized NumPy beats Python loops
- [ ] I know what `axis=0` vs `axis=1` means without looking it up

## Stretch goals

- Read about NumPy `view` vs `copy` (similar to Go slices sharing a backing array)
- Try `np.einsum` for a dot product
- Learn type hints (`def f(x: np.ndarray) -> float:`). They feel familiar from Go/Java.

## Book topics to look up

- **Müller & Guido** (*Intro to ML with Python*): introduction chapter: essential libraries (NumPy, pandas, matplotlib), Jupyter
- **Theobald** (*ML for Absolute Beginners*): the ML toolbox / development environment sections
- **Burkov** (*Hundred-Page ML Book*): notation and definitions (vectors, matrices, sets, sums). Skim now, come back to it later.
