# One-Week ML Assignment — Course Completion Predictor

Welcome, and thanks for taking this on.

## Read this part first

**We are not testing how much machine learning you already know.**

If you have never trained a model before, you can still do well on this. We have
picked a problem that is genuinely doable by a beginner in a week, and we have
listed the exact resources you need to learn each piece (see
[LEARNING_RESOURCES.md](LEARNING_RESOURCES.md)).

What we are actually looking at is:

- Can you keep going for seven days when something doesn't work?
- Do you dig into a confusing result, or do you accept the first number you get?
- Do you follow instructions precisely?
- Can you explain what you did, honestly, including the parts you didn't understand?

A submission that is careful, well-documented, honest about its gaps, and shows
steady work across the week will beat a submission with a better accuracy score
and no evidence of effort. The model score is worth **10%** of the evaluation.
We mean that.

**Getting stuck is expected and is not a failure.** How you respond to being
stuck is most of what we are measuring. There is a [HINTS.md](HINTS.md) file with
graduated hints — using it costs you nothing.

---

## Time and deadline

- **Duration:** 7 days from the day you receive this.
- **Expected effort:** 12–18 hours total. Roughly 2 hours a day.
- **Deadline:** end of day 7, your local time.

Please do not do this in one all-nighter on day 6. Part of what we look at is
whether the work is spread across the week — see the log and commit
requirements below. Two focused hours a day beats twelve panicked hours once.

If something serious comes up in your week (exams, illness, family), tell us
early and we will adjust the deadline. That is a completely normal thing to ask
for and it will not count against you. Going silent and submitting nothing will.

---

## The problem

We run a free 12-week online skills program for young people. Roughly a third of
the people who sign up actually finish it. We want to know, **early in the
program, which learners are at risk of dropping out**, so that mentors can reach
out to them while there is still time to help.

You are given data on 2,400-ish past learners: who they are, how they signed up,
and how they behaved in the early weeks. For each one you know whether they
finished the course.

**Your task:** build a model that predicts whether a learner will complete the
course, and tell us what you learned about who drops out.

The second half of that sentence matters as much as the first. A program manager
who reads your report should come away knowing something actionable.

### The data

| File | What it is |
| --- | --- |
| [data/cohort_train.csv](data/cohort_train.csv) | Training data. Has the `completed_course` column. |
| [data/cohort_holdout.csv](data/cohort_holdout.csv) | 400 learners with the answer column removed. |
| [data/DATA_DICTIONARY.md](data/DATA_DICTIONARY.md) | What each column means. |

This is **real-shaped data, not clean tutorial data.** It came out of an
operational system, and it has the problems that operational data has. Finding
those problems is part of the assignment; we have not listed them for you.

We know the true answers for the holdout file. You will submit your predictions
for it and we will score them ourselves.

> ⚠️ **One warning, and it is important.** Some columns in this dataset must
> **not** be used as inputs to your model, because the information in them would
> not exist at the moment you actually need to make a prediction. Part of your
> job is to work out which columns those are and to justify your choice in your
> report. If your model uses one of them, your result is invalid no matter how
> good the score looks. If you see a suspiciously excellent score, that is a
> clue, not a victory.

---

## What to build

The work is in three levels. **Level 1 is required.** Levels 2 and 3 are where
we see how far you're willing to push.

### Level 1 — Required (everybody must finish this)

1. **Load and explore the data.** How many rows, how many columns, what types?
   What fraction of learners completed the course?
2. **Find and fix the data quality problems.** Document every problem you found
   and what you decided to do about it. "I deleted these rows because X" is a
   perfectly good decision if you can defend it.
3. **Establish a baseline.** Before any model: what accuracy do you get by
   always predicting the majority class? Every model you build must be compared
   against this number. If your model can't beat it, that is a finding, and you
   should say so.
4. **Split your data properly** into training and testing sets, and explain why
   you can't just evaluate on the data you trained on.
5. **Train at least one model.** Logistic regression or a decision tree is a
   completely fine choice here.
6. **Evaluate it honestly.** Report accuracy, precision, recall, F1, and a
   confusion matrix. Explain in plain English what the confusion matrix means
   *for this program* — what does a false negative cost the organisation?
7. **Predict on the holdout set** and produce `predictions.csv` in exactly the
   format specified below.
8. **Write it up** in `REPORT.md` and keep `LOG.md` daily.

### Level 2 — Where good candidates go

9. **Compare at least three different models** on the same split, in a table.
10. **Use cross-validation** instead of a single train/test split, and explain
    what changed and why that's a better estimate.
11. **Engineer at least two new features** from the existing columns. Show
    whether they helped. A feature that didn't help is still a valid result —
    report it.
12. **Look at feature importance / coefficients** and tell us which factors
    actually predict dropout. This is the part the program manager cares about.
13. **Deal with the class imbalance** deliberately, and justify what you chose.
14. **Choose your decision threshold on purpose.** 0.5 is a default, not an
    answer. Given that a mentor outreach call is cheap and a dropout is
    expensive, should you be catching more at-risk learners even at the cost of
    more false alarms? Pick a threshold, and defend it.

### Level 3 — Open-ended (deliberately not specified)

15. Make this genuinely useful to a program manager who does not know what a
    model is. We are not going to tell you what that looks like. Decide
    yourself, do it, and explain your reasoning.

Level 3 is short on purpose. We want to see what you do with an instruction
that isn't spelled out.

---

## A suggested day-by-day plan

You do not have to follow this. It exists so that "I didn't know where to start"
never becomes the reason you got stuck. Each day is about 2 hours.

| Day | Goal | Done when |
| --- | --- | --- |
| **1** | Set up. Python, a virtual environment, Jupyter or VS Code, install pandas/scikit-learn/matplotlib. Load the CSV. Read the data dictionary properly. | You can print `df.shape` and `df.head()`, and you have committed a first commit. |
| **2** | Explore. Value counts on every column. Missing value counts. Histograms of the numeric columns. Completion rate broken down by a few categories. Write down every weird thing you notice, even if you don't know what to do about it yet. | You have a written list of at least 6 data problems in `LOG.md`. |
| **3** | Clean. Handle the missing values, the duplicates, the inconsistent text, the impossible numbers. Save a cleaned copy. | A cleaning script/notebook that turns the raw CSV into a clean table, and a note explaining each decision. |
| **4** | Baseline + first model. Majority-class baseline, train/test split, one model, accuracy. | You have a number that beats the baseline, and you know why the split matters. |
| **5** | Evaluate properly. Precision, recall, F1, confusion matrix. Then go back and ask whether any of your input columns is cheating. Fix it if so. | Your metrics are honest and you can explain each one out loud. |
| **6** | Improve. More models, cross-validation, feature engineering, threshold choice. Generate `predictions.csv`. | Comparison table filled in, predictions file exists and matches the format. |
| **7** | Write and record. Finish `REPORT.md`, tidy your code, write the reflection, record the video, run the submission checklist. | Everything in [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md) is ticked. |

If you finish early, don't stop — go do Level 3.

---

## What to submit

A single git repository (GitHub link, or a zip of the repo if you'd rather),
laid out like this:

```
your-submission/
├── README.md              how to run your code, in enough detail that we can
├── REPORT.md              your findings  (template provided)
├── LOG.md                 your daily work log  (template provided)
├── AI_USAGE.md            how you used AI tools  (see policy below)
├── predictions.csv        your holdout predictions  (exact format below)
├── requirements.txt       the packages you used
├── notebooks/  or  src/   your actual work
└── data/                  the CSVs we gave you (unchanged) + your cleaned copy
```

Templates for `REPORT.md`, `LOG.md`, and `AI_USAGE.md` are in
[templates/](templates/). Copy them and fill them in.

### 1. `predictions.csv` — exact format

Three columns, this header, one row per learner in the holdout file, 400 data
rows. `learner_id` copied exactly as it appears in the holdout file.

```csv
learner_id,predicted_completed,predicted_probability
L-01695,1,0.8134
L-00042,0,0.1092
```

- `predicted_completed` — `0` or `1`, integers, using **your** chosen threshold.
- `predicted_probability` — the model's probability that this learner completes,
  a number between 0 and 1, 4 decimal places.

We read this file with a script. If the header is wrong, or a `learner_id` is
missing or duplicated, or the row count is off, it fails and we cannot score
you. **Check it before you submit.** Reading a spec carefully and following it
exactly is part of the job.

### 2. `LOG.md` — your work log

One entry per day, for all seven days. For each day: the date, roughly how long
you worked, what you tried, **what went wrong**, and what you'd do next. Write it
as you go, not on the last day.

Days where you did nothing are fine — write "day 4: 0 hours, had exams" and move
on. We would much rather see an honest zero than a fabricated day. The stuck
entries are the most interesting part of the log to us.

### 3. Commit history

Work in git and commit as you go. We expect **at least 10 commits spread across
at least 4 different days.** Small commits with plain messages
("cleaned the education column", "logistic regression, 0.74 acc") are exactly
right. A single commit containing everything is a red flag for us regardless of
how good the contents are.

If you have never used git, day 1 is the time to learn it — there's a link in
the learning resources.

### 4. A 5-minute video walkthrough

Screen recording, 5 minutes, no editing needed, phone camera pointed at your
laptop is acceptable. Show us your code running, walk through one thing you
found in the data, and explain one thing you got stuck on and how you got past
it. Share as an unlisted YouTube / Google Drive / Loom link in your `README.md`.

We are not judging your presentation skills or your English. We do this because
being able to explain your own work is the whole job, and five minutes of you
talking tells us more than 500 lines of code.

---

## Using AI tools (ChatGPT, Claude, Copilot, etc.)

**You are allowed to use them.** We use them. Pretending otherwise would be
silly.

Two conditions:

1. **Disclose it** in `AI_USAGE.md` — what you used it for, and roughly how much
   of the work it did. Honest disclosure is not penalised in any way.
2. **You must understand every line you submit.** In the video we may ask about
   any part of your code. "The AI wrote it and I'm not sure why it works" is a
   fail — not because you used AI, but because you shipped something you don't
   understand.

Code you can explain, from any source, is fine. Code you can't explain is not.
A candidate who used AI heavily, said so, and understands the result completely
scores better than one who hid it.

---

## How we will evaluate this

| What | Weight | What we're looking for |
| --- | --- | --- |
| **Effort and consistency** | 30% | The log, the commit history spread across days, evidence you kept going when stuck. |
| **Process and rigour** | 30% | Did you clean the data thoughtfully? Baseline before model? Honest evaluation? Did you catch the columns you shouldn't have used? |
| **Communication and honesty** | 20% | Is the report clear? Do you say what you don't know? Does the video show you understand your own work? |
| **Initiative (Level 2 & 3)** | 10% | How far past the required minimum did you go, without being told to? |
| **Model performance** | 10% | Holdout F1 versus the majority-class baseline. |

Notice what's small. A mediocre model, thoroughly understood and clearly
explained, scores well here. An excellent model you can't explain does not.

### Things that will actually sink a submission

- Nothing submitted, and no message telling us why.
- One commit, dated the last day.
- A log invented on day 7 to look like it was written daily. We can tell.
- Metrics we can't reproduce from your code.
- A model that uses the post-outcome columns, with no acknowledgement of it.
- Claiming you understand code that you clearly don't.

### Things that will not hurt you

- A model that barely beats the baseline, if you investigated why.
- Not finishing Level 2 or 3, if Level 1 is solid.
- Asking us questions during the week.
- Using every hint in `HINTS.md`.
- Saying "I could not work out how to do X, here is what I tried."

---

## Asking questions

Email us. Genuinely. Asking a good question is a positive signal, not an
admission of weakness — we would rather work with someone who asks on day 2 than
someone who silently stays blocked until day 6.

Two things we won't do: write your code, or tell you which columns to drop.

---

Good luck. We're looking forward to reading it.
