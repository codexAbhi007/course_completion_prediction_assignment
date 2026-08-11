# Hints

**Using these does not cost you marks.** Not using them when you're badly stuck
does — because you'll waste a day of your week.

The only rule: **note in `LOG.md` which hints you opened and on which day.**
Something like `opened hint 4a, still couldn't get the split working`. Honest
hint use is completely fine. Undisclosed hint use is dishonesty, which is the
one thing that will actually sink you.

Each hint has levels. Read level 1 first, go try again, and only come back for
level 2 if you're still stuck. Please don't read this file straight through on
day 1 — you'll take the fun out of it and you'll learn a lot less.

**Rule of thumb: if you have been stuck on the same thing for more than 45
minutes, open a hint or email us.** Grinding for four hours on something a hint
would have fixed in five minutes is not determination, it's just expensive.

---

## Hint 1 — I can't get Python / the libraries set up

**1a.** You want three things: Python 3.10 or newer, a virtual environment, and
these packages: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`,
`jupyter`. The `requirements.txt` in `templates/` has them.

**1b.** In a terminal, in your project folder:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate
pip install -r requirements.txt
```

If `python` isn't found, install it from python.org and tick "Add Python to
PATH" during installation.

**1c.** If you lose more than an hour to environment problems, stop and use
[Google Colab](https://colab.research.google.com/) instead — it's free, runs in
the browser, and has all these packages pre-installed. Upload the CSVs and get
on with the actual assignment. Using Colab is a perfectly acceptable choice; say
so in your log. Note that you'll still need to get your notebooks into a git
repo at the end (Colab has "File → Download .ipynb").

---

## Hint 2 — I don't know what "exploring the data" means in practice

**2a.** It means answering questions about the data with code, and writing down
the answers. Start with these: How many rows and columns? What type is each
column? How many missing values per column? For every text column, what are the
unique values and how often does each appear? For every number column, what's
the min, max, mean, and does the distribution look sane?

**2b.** In pandas, the functions that answer those are `.shape`, `.info()`,
`.describe()`, `.isna().sum()`, `.nunique()`, `.value_counts()`,
`.duplicated().sum()`, and `.hist()`. Run every one of them on this dataset
before you write another line of code.

**2c.** Then the question that actually matters for this problem: for each
category, what fraction of those learners completed the course?
`df.groupby('payment_plan')['completed_course'].mean()` is the shape of that
question. Do it for every categorical column. This is where your report's
findings will come from.

---

## Hint 3 — I don't know how to fix the messy data

**3a.** For each problem, you have to make a decision and be able to defend it.
There is rarely one correct answer. The decisions available to you are usually:
drop the rows, drop the column, replace the bad values with something sensible
(a mean, a median, a "Unknown" category), or repair them (normalise the text,
reparse the dates).

**3b.** Specific techniques you'll need here:
- Inconsistent text like `Bachelors` / `bachelors` / `B.Tech`: `.str.strip()`,
  `.str.lower()`, then map the variants to one canonical value with `.replace()`
  or a dictionary and `.map()`.
- Exact duplicate rows: `.drop_duplicates()`.
- Impossible numbers (a 199-year-old, 118% of videos watched): decide a valid
  range, then either clip to it or set the out-of-range values to missing and
  treat them like the other missing values.
- Missing numbers: `.fillna()` with the median is a reasonable default. Say that
  you chose the median and why.
- Mixed date formats: `pd.to_datetime(col, errors='coerce')` will handle some and
  give you `NaT` for the ones it can't. Look at what fails, then handle those
  separately. Ask yourself whether you need the date at all, or only something
  derived from it.
- Rows with no target value: you cannot train on these. Think about whether they
  belong in your training data at all.

**3c.** A trap worth naming: if you fill missing values using the mean of the
*whole* dataset and then split into train and test, information from your test
set has leaked into your training. The correct order is split first, then compute
fill values from the training set only. If that sounds fiddly, look up
scikit-learn's `Pipeline` and `SimpleImputer` — that's exactly the problem they
exist to solve. It is completely fine to do the simple thing and note the
limitation in your report.

---

## Hint 4 — I don't understand the train/test split, or why it matters

**4a.** If you test a model on the same rows you trained it on, it can score well
by memorising rather than by learning anything general. That number tells you
nothing about new learners. So you hold some rows back, train on the rest, and
score on the held-back rows.

**4b.** `from sklearn.model_selection import train_test_split`, then
`train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)`. Set
`random_state` so your results are reproducible — you'll be glad of it when you
compare models. `stratify=y` keeps the completion rate the same in both halves,
which matters when the classes are imbalanced like they are here.

**4c.** A single split is a noisy estimate — with a different `random_state`
you'd get a different number, sometimes by several points. Cross-validation runs
the split several times and averages, which is why Level 2 asks for it. See
`cross_val_score`.

---

## Hint 5 — my model's accuracy looks amazing (or I'm not sure if it's too good)

**5a.** Go back and read the warning in the README, and the "when each field
becomes known" section of the data dictionary. Then ask yourself, for every
single column you fed the model: *at the moment I need to make this prediction,
would this value actually exist yet?*

**5b.** Try this: look at how strongly each of your input columns relates to the
target on its own. `df.groupby(col)['completed_course'].mean()` for categories,
`df.corr()` for numbers. If one column almost perfectly determines the answer by
itself, you have not found a brilliant predictor. You have found a column that is
a *consequence* of the outcome rather than a cause of it — a column that only got
its value after the thing you're predicting had already happened.

**5c.** This is called **target leakage**, and it is one of the most common ways
real ML projects fail — often silently, in production, months later. Two columns
in this dataset are contaminated this way. Find them, drop them, retrain, and
write about it in your report: what you found, how you noticed, and what your
scores were before and after. Honestly, this is the single most valuable thing
in the whole assignment, and a report that walks through this discovery well
impresses us more than any accuracy number. Once they're gone, expect something
in the region of 0.75–0.80 accuracy. That is a good result here, not a bad one.

---

## Hint 6 — accuracy seems high but the model is useless / I don't get precision and recall

**6a.** About 37% of learners complete. So a model that predicts "nobody
completes" for every single learner scores 63% accuracy while being completely
worthless. That's why the README insists you compute the majority-class baseline
first, and why accuracy alone is a bad metric for imbalanced data.

**6b.** The confusion matrix splits your errors into two kinds. For this problem,
frame them in the program's terms: a learner you predicted would complete but
who actually dropped out is a learner nobody called — a missed intervention. A
learner you flagged as at-risk who would have finished anyway costs a mentor a
phone call. Those two mistakes are not equally expensive. `classification_report`
and `confusion_matrix` in `sklearn.metrics` give you the numbers; the
interpretation is your job, and it's the part we read most closely.

**6c.** Precision = of the learners I flagged, what fraction were really at
risk. Recall = of the learners really at risk, what fraction did I flag. You
trade one against the other by moving your decision threshold: use
`predict_proba` to get probabilities instead of `predict`, then choose your own
cutoff instead of accepting 0.5. Given that a phone call is cheap and losing a
learner is not, which of the two would you rather have more of? Answer that in
the report, then set your threshold to match.

---

## Hint 7 — the categorical columns break scikit-learn

**7a.** Most scikit-learn models only accept numbers. Text columns must be
converted first.

**7b.** For categories with no natural order (`device`, `referral_source`), use
one-hot encoding: `pd.get_dummies()` or `OneHotEncoder`. For genuinely ordered
ones (`city_tier`), a single number can be reasonable — but say why you chose
that. Don't just assign 1/2/3/4 to unordered categories and move on, because you
are then telling the model that `tablet` is somehow between `laptop` and
`desktop`.

**7c.** Whatever encoding you choose, the holdout file must be encoded exactly
the same way, with the same columns in the same order. This is the number one
source of "it worked in training and exploded on the holdout". A `Pipeline` or a
`ColumnTransformer` handles it for you. If you're doing it by hand, use
`df.reindex(columns=training_columns, fill_value=0)` and check your shapes match.

---

## Hint 8 — I have a model but I don't know how to make it better

**8a.** In rough order of how much they usually help: fix the data properly,
engineer better features, try a different model family, then tune
hyperparameters. Most beginners do these in exactly the reverse order and are
disappointed.

**8b.** Feature engineering ideas for this dataset — you should think of your own
too: an engagement ratio like assignments submitted per login; the gap between
hours pledged at signup and actual observed behaviour; whether the learner has
logged in at all recently as a yes/no flag; binning age into groups; the month of
signup.

**8c.** Models worth comparing here: `LogisticRegression` (a strong, honest,
interpretable baseline — do not skip it), `DecisionTreeClassifier` (easy to
explain, watch out for overfitting), `RandomForestClassifier` (usually the best
score of the three), `GradientBoostingClassifier`. Then `GridSearchCV` for
tuning. Keep a table of every result as you go — you will want it for the report
and you will not remember the numbers on day 7.

---

## Hint 9 — I can't get `predictions.csv` right

**9a.** Read the holdout CSV, apply the *exact same* cleaning and encoding steps
you applied to the training data, call `predict_proba` on it, and write out three
columns. Check the row count is 400 and that `learner_id` came straight from the
holdout file rather than being regenerated by you.

**9b.** Verification code — run this before you submit, and paste the output into
your log:

```python
import pandas as pd
p = pd.read_csv("predictions.csv")
h = pd.read_csv("data/cohort_holdout.csv")
assert list(p.columns) == ["learner_id", "predicted_completed", "predicted_probability"]
assert len(p) == len(h) == 400
assert p["learner_id"].is_unique
assert set(p["learner_id"]) == set(h["learner_id"])
assert p["predicted_completed"].isin([0, 1]).all()
assert p["predicted_probability"].between(0, 1).all()
assert p.notna().all().all()
print("predictions.csv looks valid")
print(p["predicted_completed"].value_counts())
```

**9c.** If cleaning the holdout crashes, it's almost always because a category
appears in the holdout that wasn't in your training data, or because your
one-hot columns don't line up. See hint 7c.

---

## Hint 10 — I'm out of time and something is unfinished

Submit anyway. Then, in `REPORT.md`, write plainly what is missing, why, and what
you would do with two more days.

An honest partial submission with a clear account of where it stopped is a
genuinely good outcome and we will read it seriously. Silence is the only
answer we can't work with.
