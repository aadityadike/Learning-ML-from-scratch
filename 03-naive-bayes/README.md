# Project 03: Naive Bayes spam filter

**Time:** weeks 5-6

## Goal

Build a working SMS spam filter from scratch using Bayes' theorem. Turn text into numbers, apply probability directly, and see how a "wrong" independence assumption still produces a useful classifier. This project is my probability course applied.

## Concepts I'll learn

- Text as data: turning messages into numeric features
- Tokenization: splitting text into words (lowercasing, punctuation)
- Bag-of-words: count each word and ignore order
- Classification: predicting a category, not a number
- **Prior:** P(spam) before reading the message
- **Likelihood:** P(word | spam), how common a word is in spam
- **Posterior:** P(spam | message), what we actually want
- Laplace (add-one) smoothing: handling words never seen in a class
- Log-probabilities: multiplying many small numbers underflows to 0, so add logs instead

## Math involved

- Conditional probability: P(A|B) = P(A and B) / P(B)
- **Bayes' theorem:** P(spam | words) = P(words | spam) · P(spam) / P(words)
- **Independence assumption (the "naive" part):** P(w₁, w₂, …, wₙ | spam) ≈ P(w₁|spam) · P(w₂|spam) · … · P(wₙ|spam)
- Why P(words) can be dropped when comparing classes: it's the same for both
- argmax: pick the class with the highest score
- Logs: log(a · b) = log a + log b
- Laplace smoothing: P(w | c) = (count(w, c) + 1) / (total words in c + |V|), where |V| = vocabulary size

## Dataset suggestion

**SMS Spam Collection** from the UCI Machine Learning Repository (~5,574 messages labeled `ham`/`spam`). It's tab-separated: label, then message text. Also on Kaggle as "SMS Spam Collection Dataset".

Save to `03-naive-bayes/data/`.

## Tasks

- [ ] Load the data; check class balance (what % is spam?)
- [ ] On paper: a 4-message toy dataset; compute P(spam | "free money") by hand
- [ ] Write a `tokenize(text)` function
- [ ] Build the vocabulary from training messages only
- [ ] Count words per class
- [ ] Compute priors
- [ ] Compute likelihoods with Laplace smoothing; try without smoothing to see what breaks
- [ ] Score in log space; compare a long message's score in normal vs log space
- [ ] **From scratch:** the full classifier
- [ ] Train/test split; accuracy on test set
- [ ] Inspect misclassified messages: why did it get them wrong?
- [ ] Top 20 most "spammy" and most "hammy" words
- [ ] **Library:** sklearn comparison
- [ ] Classify 5+ messages I write myself
- [ ] Write a paragraph: why is it called "naive", and why does it still work?

## From scratch part

File: `naive_bayes.py`. Plain Python (dicts/`Counter`) is fine for counting; NumPy is optional.

- `tokenize(text) -> list[str]`
- `class NaiveBayes:`
  - `fit(messages, labels)`: compute priors and smoothed word likelihoods
  - `predict_log_scores(message)`: log score per class
  - `predict(message)`: argmax of the scores

## Library part

- `sklearn.feature_extraction.text.CountVectorizer`: compare its vocabulary with mine
- `sklearn.naive_bayes.MultinomialNB` (its `alpha=1.0` is Laplace smoothing)
- Compare test accuracy, and check where my predictions and sklearn's disagree

## Done when

- [ ] The filter correctly classifies messages I type myself
- [ ] My accuracy is close to sklearn's (and I can explain any gap, e.g. tokenization differences)
- [ ] I can explain why "naive" is in the name, and why the assumption is wrong but harmless enough

## Stretch goals

- TF-IDF instead of raw counts (`TfidfVectorizer`)
- Bigrams (pairs of words) as features
- Bernoulli Naive Bayes (word present/absent) vs Multinomial
- Precision and recall for spam (a preview of Project 04): is missing spam or blocking real messages worse?

## Book topics to look up

- **Theobald:** classification basics; Bayes / probability if your edition covers it
- **Müller & Guido:** supervised learning: naive Bayes classifiers; working with text data: bag-of-words, `CountVectorizer`, stopwords, tf-idf
- **Burkov:** notation chapter: random variables, Bayes' rule
- **Probability course:** conditional probability, Bayes' theorem, independence
