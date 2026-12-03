# Project 01: Data exploration

**Time:** weeks 1-2

## Goal

Take a real dataset, clean it, and describe what it says using numbers and plots. Build intuition for distributions and relationships before modeling anything. Implement the core descriptive statistics myself.

## Concepts I'll learn

- pandas `DataFrame` and `Series`: selecting, filtering, `groupby`, `value_counts`
- Missing values: detecting them, dropping vs filling (mean/median/mode), and the trade-offs
- Distributions: shape, skew, multiple peaks
- Mean vs median, and why skewed data (prices, fares, incomes) makes them differ
- Variance and standard deviation: spread, in squared units vs original units
- Correlation: strength and direction of a linear relationship; correlation ≠ causation
- Outliers: box plots, the IQR rule
- Plots: histograms, box plots, scatter plots, correlation heatmaps

## Math involved

Descriptive statistics, tied directly to my stats course:
- Mean: x̄ = (1/n) Σ xᵢ
- Variance: population (divide by n) vs sample (divide by n − 1). Know why both exist and which pandas uses by default.
- Standard deviation: √variance
- Pearson correlation: r = cov(x, y) / (σₓ σᵧ), ranging from −1 to 1
- Quartiles and IQR = Q3 − Q1; outlier if below Q1 − 1.5·IQR or above Q3 + 1.5·IQR

## Dataset suggestion

- **Titanic:** `sns.load_dataset("titanic")` (easiest), or Kaggle "Titanic: Machine Learning from Disaster"
- **Housing (alternative):** `sklearn.datasets.fetch_california_housing(as_frame=True)`, or Kaggle "House Prices: Advanced Regression Techniques"

Titanic has interesting missing values (`age`, `deck`) and categorical columns. California housing is cleaner and fully numeric, which makes it good for Project 02. Pick Titanic here if unsure.

Save raw files in `01-data-exploration/data/` (git-ignored).

## Tasks

- [ ] Load the dataset into a DataFrame; run `head()`, `info()`, `describe()`, `dtypes`
- [ ] List each column: numeric or categorical? What does it mean?
- [ ] Count missing values per column; decide per column: drop, fill, or leave. Write down why.
- [ ] Histograms for every numeric column; describe each shape in one sentence
- [ ] Table of mean vs median per numeric column; explain the biggest gaps
- [ ] Variance and std per column; interpret std in the column's own units
- [ ] Correlation matrix + heatmap (seaborn)
- [ ] Scatter plots for the 2-3 most correlated pairs
- [ ] Box plots; flag outliers with the IQR rule
- [ ] `groupby` analysis (e.g. survival rate by sex and class)
- [ ] **From scratch:** implement the stats functions (see below)
- [ ] **Compare:** my functions vs pandas/NumPy
- [ ] Write the summary (see "Done when")

## From scratch part

File: `stats_from_scratch.py`. Implement with NumPy basics only (`np.sum`, `np.sqrt`, arithmetic). **No** `np.mean`, `np.var`, `np.std`, or `np.corrcoef`.

- `mean(x)`
- `median(x)`: sort, then handle even vs odd length
- `variance(x, sample=True)`: support both n and n − 1
- `std(x, sample=True)`
- `covariance(x, y)`
- `correlation(x, y)`
- `iqr_outliers(x)`: returns a boolean mask

Then in the notebook, check each against `pd.Series.mean/var/std/corr` and `np.percentile`. Watch out: pandas `var()` defaults to `ddof=1` and NumPy `np.var()` defaults to `ddof=0`.

## Library part

pandas `describe()`, `.corr()`, `.var()`, `.std()`; seaborn `histplot`, `boxplot`, `heatmap`, `scatterplot`.

## Done when

- [ ] My from-scratch stats match pandas to ~1e-9 (and I can explain any `ddof` mismatch)
- [ ] I've written a **short summary** (5-10 sentences) at the bottom of this README describing what the data says, with each claim backed by a specific plot or number

## Stretch goals

- Plot a normal distribution over a histogram; does the column look normal?
- Spearman correlation vs Pearson: when do they differ?
- Explore the second dataset (housing) quickly with the same workflow
- Find an example in the data where correlation clearly isn't causation

## Book topics to look up

- **Theobald:** data scrubbing, missing data, one-hot encoding (preview), data visualization basics
- **Müller & Guido:** introduction chapter: pandas, matplotlib; a first look at the data
- **Burkov:** basic practice: dealing with missing features, data imputation techniques
- **Stats course:** descriptive statistics, measures of center and spread, correlation

## My summary

_(Write this yourself when done.)_
