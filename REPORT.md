# Report — Course Completion Predictor

**Name:** Abhirup Ghosh
**Dates worked:** 11/08/2026
**Total hours (your honest estimate):** ~1.5 hours
**Video walkthrough:**

## 1. Objective

The objective of this project is to predict whether a learner will complete a 12-week online skills program using information available by the end of week 3. During the initial exploration, I examined the structure of the dataset, measured the completion rate, identified missing values, and reviewed the data dictionary. The most important finding from the first session was that some columns contain information that becomes available only after the course has ended, which means they must be excluded from the model to avoid data leakage.

## 2. The Data

### What I found when I explored it

The training dataset contains **2,484 learner records** and **19 columns**. The holdout dataset contains **400 learner records** and has the target column removed.

The target variable is `completed_course`, where `1` indicates that a learner completed the program and `0` indicates that the learner dropped out.

The class distribution is moderately imbalanced:

* **63.1%** did not complete the course
* **36.9%** completed the course

This means that a simple majority-class prediction would already achieve roughly **63% accuracy**, which will later be used as a baseline for comparison.

### Data problems I found and what I did about them

| # | Problem                                                          |                  How many rows | What I did                | Why                                                                    |
| - | ---------------------------------------------------------------- | -----------------------------: | ------------------------- | ---------------------------------------------------------------------- |
| 1 | Missing values in `final_score`                                  |                           1322 | Identified and documented | Need to determine whether the column should be excluded                |
| 2 | Missing values in `notes`                                        |                           1244 | Identified and documented | Need to determine whether the column should be excluded                |
| 3 | Missing values in `completed_course`                             |                              9 | Identified and documented | Rows with missing target labels cannot be used for supervised learning |
| 4 | Missing values across several demographic and engagement columns | 53–152 depending on the column | Identified and documented | Will require a consistent preprocessing strategy                       |

### Columns I excluded from the model, and why

After reading the data dictionary, I identified several columns that should not be used as model inputs because they would not be available at the end of week 3, when the prediction is supposed to be made.

| Column               | Excluded because                                           |
| -------------------- | ---------------------------------------------------------- |
| `learner_id`         | Unique identifier with no predictive meaning               |
| `certificate_issued` | Populated after the 12-week program ends                   |
| `final_score`        | Computed at program close from all 12 weeks of assessments |
| `notes`              | Free-text field that can be edited at any time             |

The assignment specifies that predictions must be made at the **end of week 3**, so `certificate_issued` and `final_score` contain future information. Using them would cause **data leakage** and lead to unrealistically optimistic model performance.

## 6. Honesty section

### Things I did not understand

I understand the concept of data leakage, but I have not yet measured how much it affects model performance in practice.

### Things I got wrong along the way

I initially thought `certificate_issued` could be treated like an ordinary feature. After reading the data dictionary carefully, I realized that it is populated after the course ends and therefore must be excluded from the model.
