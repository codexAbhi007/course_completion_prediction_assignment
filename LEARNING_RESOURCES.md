# Learning Resources

You are not expected to know any of this already. This page exists so that
"I didn't know the material" is never the thing that stops you.

**You do not need to read all of it.** Read what you need for the day you're on.
A common way to lose the week is to spend five days on tutorials and one rushed
day on the assignment. Aim for roughly one hour of learning per two hours of
doing, and learn things when you hit them rather than in advance.

## If you only use one thing

**[Kaggle Learn](https://www.kaggle.com/learn)** — free, short, browser-based,
hands-on. Four micro-courses cover essentially this entire assignment:

1. [Pandas](https://www.kaggle.com/learn/pandas) — loading and manipulating data
2. [Data Cleaning](https://www.kaggle.com/learn/data-cleaning) — missing values, inconsistent text
3. [Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) — models, train/test split
4. [Intermediate Machine Learning](https://www.kaggle.com/learn/intermediate-machine-learning) — pipelines, cross-validation, categorical encoding, **and a lesson on data leakage that is directly relevant to this assignment**

Doing 1–3 gets you through Level 1. Course 4 gets you through Level 2.

## By topic

**Python, if you're rusty**
- [Official Python tutorial](https://docs.python.org/3/tutorial/) — sections 3–5 are enough
- [Automate the Boring Stuff](https://automatetheboringstuff.com/) — free online, very beginner-friendly

**pandas**
- [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) — the official quick tour
- [pandas API reference](https://pandas.pydata.org/docs/reference/index.html) — for looking up a specific function

**Machine learning concepts**
- [Google's Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) — excellent on the *why*; the sections on classification, precision/recall, and thresholds map exactly onto what this assignment asks for
- [StatQuest on YouTube](https://www.youtube.com/@statquest) — the clearest explanations of logistic regression, decision trees, random forests, ROC/AUC and confusion matrices that exist. Genuinely worth your time.

**scikit-learn**
- [Getting started](https://scikit-learn.org/stable/getting_started.html)
- [Metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html) — for precision, recall, F1, confusion matrix
- [Pipelines](https://scikit-learn.org/stable/modules/compose.html) — not required, but it will make Level 2 much less painful
- [Example gallery](https://scikit-learn.org/stable/auto_examples/index.html) — copyable working code

**git and GitHub** (required for submission)
- [GitHub's Hello World guide](https://docs.github.com/en/get-started/start-your-journey/hello-world) — enough to create a repo and commit
- [Learn Git Branching](https://learngitbranching.js.org/) — interactive, if you want to understand what's happening

**If your setup is fighting you**
- [Google Colab](https://colab.research.google.com/) — free notebooks in the browser with everything pre-installed. A completely legitimate way to do this assignment.

## Two habits worth more than any tutorial

**Read the error message.** All of it, including the last line, which is usually
the actual problem. Then paste it into a search engine. This single habit is most
of what separates people who can learn programming from people who can't.

**Write down what you tried.** When you fix something after 40 minutes of
flailing, note in `LOG.md` what the cause was. You will hit the same class of bug
again on day 5, and future-you will thank present-you. It also makes your log —
which we read carefully — much more interesting.
