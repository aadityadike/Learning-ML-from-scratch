# Project 05: K-means clustering

**Time:** weeks 9-10

## Goal

Find groups in data with no labels. Implement k-means from scratch, watch the centroids move, learn how to choose k, and understand where k-means breaks. Get a first intuition for PCA.

## Concepts I'll learn

- Unsupervised learning: no y, only X
- Distance metrics: Euclidean (and a look at Manhattan)
- Centroids: the "average point" of a cluster
- The k-means loop: assign each point to the nearest centroid, move each centroid to the mean of its points, repeat
- Convergence: when assignments stop changing
- Initialization matters: random init vs k-means++
- Inertia (within-cluster sum of squares) and the elbow method for choosing k
- Feature scaling: why a feature measured in dollars dominates one measured in years
- PCA for visualization: squash many dimensions into 2 while keeping as much spread as possible
- Limits: k-means assumes round, similar-sized clusters

## Math involved

- Euclidean distance: d(a, b) = √( Σ (aᵢ − bᵢ)² )
- Vector norm: ‖x‖ = √( Σ xᵢ² ), so d(a, b) = ‖a − b‖
- Mean of vectors (centroid) = average each coordinate separately
- Inertia = Σ over points of ‖x − its centroid‖²
- argmin: index of the nearest centroid
- **PCA intuition:** variance as "spread"; projecting points onto a line; the first principal component is the direction of maximum variance. Eigenvectors are a preview here, not a requirement.
- Broadcasting trick: computing all point-to-centroid distances at once with shapes `(n, 1, d) − (1, k, d)`

## Dataset suggestion

- **Mall Customers** (Kaggle: "Mall Customer Segmentation Data"): annual income vs spending score gives nice visible clusters in 2D
- **Synthetic:** `sklearn.datasets.make_blobs` (works well), `make_moons` / `make_circles` (where k-means fails)
- **Color compression:** any photo of your own, loaded with `matplotlib.pyplot.imread`

## Tasks

- [ ] Generate blobs with `make_blobs`; plot them
- [ ] Euclidean distance by hand for 2 points; then a vectorized distance matrix in NumPy
- [ ] **From scratch:** k-means
- [ ] Plot centroids at each iteration (a grid of subplots, or an animation)
- [ ] Run with 5 different random seeds; compare results and inertia
- [ ] Elbow plot: inertia vs k = 1…10
- [ ] Mall customers: cluster on income + spending score; describe each cluster in plain English (who are these customers?)
- [ ] Add age, cluster with and without scaling, compare
- [ ] PCA: by hand on a tiny 2D dataset (center the data, find the direction of most spread); then `PCA(n_components=2)` on the full feature set to plot clusters
- [ ] **Library:** sklearn comparison
- [ ] Failure case: `make_moons`; show and explain why k-means fails
- [ ] Color compression: cluster pixel RGB values, replace each pixel with its centroid color

## From scratch part

File: `kmeans.py`.

- `init_centroids(X, k, rng)`: pick k random points
- `assign_clusters(X, centroids)`: vectorized nearest-centroid labels
- `update_centroids(X, labels, k)`
- `inertia(X, labels, centroids)`
- `fit(X, k, max_iters, rng)`: returns `centroids, labels, history` (history = centroids per iteration, for plotting)
- Handle the edge case: a cluster with no points

## Library part

- `sklearn.cluster.KMeans`: compare centroids (order may differ), labels, and `inertia_`
- `sklearn.decomposition.PCA`: `explained_variance_ratio_`
- `sklearn.preprocessing.StandardScaler`

## Done when

- [ ] My k-means finds the same clusters as sklearn on blobs (up to label order)
- [ ] I can explain the elbow plot I made
- [ ] I can explain **what k-means can't do** (non-spherical clusters, very different sizes/densities, choosing k by itself, outliers) and show at least one failure on a plot

## Stretch goals

- Implement k-means++ initialization
- DBSCAN on `make_moons` (sklearn): why does it succeed where k-means fails?
- Silhouette score as an alternative to the elbow method
- PCA from scratch with `np.linalg.eig` on the covariance matrix (or SVD)

## Book topics to look up

- **Theobald:** clustering / k-means, the elbow method, scaling
- **Müller & Guido:** unsupervised learning: preprocessing and scaling, PCA, k-means clustering (including its failure cases), comparing clustering algorithms
- **Burkov:** unsupervised learning: clustering (k-means, DBSCAN), dimensionality reduction (PCA); basic practice: normalization and standardization
- **Math:** vectors, norms, distance, variance, projection
