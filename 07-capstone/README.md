# Project 07: Capstone

**Time:** weeks 13-16

## Goal

Run a complete ML project end to end on a dataset I personally care about: from a question to a served model, with honest evaluation and a write-up in my own words. Bring my Go skills in for the serving part.

## Concepts I'll learn

- Turning a vague interest into a precise, answerable ML question
- Choosing a metric that matches the real-world goal
- Feature engineering: creating useful inputs from raw data
- Baselines: the dumbest reasonable model, which every real model must beat
- Model comparison with cross-validation (not test-set peeking)
- Error analysis: studying what the model gets wrong
- Pipelines: preprocessing + model as one object (prevents leakage)
- Model persistence: saving and loading a trained model
- Serving: wrapping a model in an API

## Math involved

Everything so far, applied: statistics for exploration, the loss and metric for the chosen task, cross-validation logic. Possibly basic hypothesis testing ("is model B really better than model A, or is it noise?").

## Dataset suggestion

I choose. Ideas if stuck (ask Claude for help picking):
- Something from my own life or work: my own logs, spending, fitness/sleep data, commute times
- Go ecosystem data: GitHub repo stats, Go package download counts, issue-triage classification
- Kaggle/UCI tabular datasets in a domain I find interesting: sports, games, music, weather, energy use

Good capstone dataset checklist: a few thousand+ rows, a clear target column, some messiness, and a question I actually want answered.

## Tasks

- [ ] Pick the dataset; write down **why** I care
- [ ] Define the question, the target, and the success metric (and why that metric)
- [ ] Hold out a final test set and don't touch it until the end
- [ ] Clean the data (document every decision)
- [ ] Exploratory analysis with plots (reuse the Project 01 workflow)
- [ ] Feature engineering: at least 3 engineered features, with a reason for each
- [ ] Baseline model (e.g. predict the mean or the majority class)
- [ ] Try at least 3 models (e.g. linear/logistic, tree, random forest), all inside `Pipeline`s
- [ ] Compare with cross-validation; tune the best 1-2 with `GridSearchCV`
- [ ] Final evaluation on the held-out test set, done once
- [ ] Error analysis: inspect the worst predictions; find patterns
- [ ] Save the best pipeline with `joblib`
- [ ] Serve it (see below)
- [ ] Write the write-up (see "Done when")

## From scratch part

Use at least one of my own implementations from earlier projects as one of the compared models, and see how it holds up on real messy data next to sklearn's.

## Library part

- sklearn `Pipeline`, `ColumnTransformer`, `OneHotEncoder`, `StandardScaler`
- Multiple estimators + `cross_val_score` / `GridSearchCV`
- `joblib.dump` / `joblib.load`

## Serving the model

Pick one:
1. **Python API:** a small FastAPI or Flask app with a `POST /predict` endpoint that loads the saved pipeline (`pip install fastapi uvicorn`)
2. **Go service calling Python:** a Go HTTP service that validates input and calls the Python prediction API over HTTP. This mirrors many real production setups.
3. **Go-native inference (stretch):** export the model to ONNX (`skl2onnx`) and run it from Go with an ONNX runtime binding. For a linear/logistic model, I could even reimplement inference in Go from the saved coefficients.

Whichever I choose: request/response JSON schema, input validation, and a test that sends a sample request.

## Done when

- [ ] A model is served and answers a real request
- [ ] A **write-up below, written by me**, explains:
  - the problem and why it matters to me
  - the approach (data, features, models, evaluation)
  - results, with honest numbers vs the baseline
  - **what failed** and what I learned from it
  - what I'd do next

## Stretch goals

- Containerize the service (Dockerfile)
- Log predictions; plan for monitoring data drift
- Statistical comparison of the top 2 models (paired test over CV folds)
- Option 3 above: inference natively in Go

## Book topics to look up

- **Theobald:** building a model in Python (end-to-end example), model optimization
- **Müller & Guido:** representing data and engineering features; model evaluation and improvement; algorithm chains and pipelines; the wrapping-up chapter on approaching an ML problem and going to production
- **Burkov:** basic practice (feature engineering, algorithm selection, the three sets: train/validation/test); problems and solutions
- **Stats course:** hypothesis testing basics, correlation vs causation

## My write-up

_(Write this yourself.)_
