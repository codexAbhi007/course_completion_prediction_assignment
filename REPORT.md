# Report — Course Completion Predictor

**Name:** Abhirup Ghosh
**Dates worked:** 11/08/2026 – 13/08/2026
**Total hours:** ~5 hours
**Video walkthrough:**

## 1. Summary — read this if you read nothing else

I built the initial data preparation pipeline and trained the first baseline machine learning model for predicting course completion. The workflow now includes data cleaning, duplicate removal, categorical normalization, feature engineering from signup dates, and a preprocessing pipeline for handling missing values and categorical encoding. A Logistic Regression model was trained on a train/validation split and used as the first baseline classifier. The most useful lesson so far is that careful preprocessing is essential because inconsistent categories and missing-value formats can prevent a model from training correctly.

## 2. The data

### What I found when I explored it

The original training dataset contained **2,484 learner records** and **19 columns**. The holdout dataset contains **400 learner records** and has the target column removed.

The target variable is `completed_course`, where `1` indicates that a learner completed the program and `0` indicates that the learner dropped out.

The class distribution is moderately imbalanced:

* **63.1%** did not complete the course
* **36.9%** completed the course

This means that a simple majority-class prediction would already achieve roughly **63% accuracy**, which will later be used as a baseline for comparison.

After cleaning, removing leakage columns, normalizing categories, and deleting exact duplicate rows, the working dataset contains **2,401 rows and 17 columns**.

### Data problems I found and what I did about them

| # | Problem                                                              |                  How many rows | What I did                                                             | Why                                                           |
| - | -------------------------------------------------------------------- | -----------------------------: | ---------------------------------------------------------------------- | ------------------------------------------------------------- |
| 1 | Exact duplicate rows                                                 |                             83 | Removed them                                                           | Duplicate records should not be counted twice during training |
| 2 | Mixed `city_tier` labels (`1`, `Tier 1`, `t1`, etc.)                 |                Multiple values | Standardized into `Tier 1`, `Tier 2`, and `Tier 3`                     | Consistent categories are required for modeling               |
| 3 | Mixed `education` labels (`bachelors`, `Bachelor's`, `b.tech`, etc.) |                Multiple values | Normalized into consistent education categories                        | Reduced fragmentation of categorical values                   |
| 4 | Mixed `device` labels (`phone`, `notebook`, `pc`, etc.)              |                Multiple values | Mapped into `mobile`, `laptop`, `desktop`, and `tablet`                | Simplified categorical encoding                               |
| 5 | Mixed `has_mentor` values (`Yes`, `Y`, `TRUE`, `1`, etc.)            |                Multiple values | Standardized into `yes` and `no`                                       | Created a consistent binary category                          |
| 6 | Inconsistent `signup_date` formats                                   |                      Many rows | Parsed into a datetime format and extracted month and weekday features | Made the date usable as model input                           |
| 7 | Missing values across several demographic and engagement columns     | 49–149 depending on the column | Identified and retained for later imputation                           | Missing values will be handled during preprocessing           |

### Columns I excluded from the model, and why

After reading the data dictionary, I identified several columns that should not be used as model inputs because they would not be available at the end of week 3, when the prediction is supposed to be made.

| Column               | Excluded because                                           |
| -------------------- | ---------------------------------------------------------- |
| `learner_id`         | Unique identifier with no predictive meaning               |
| `certificate_issued` | Populated after the 12-week program ends                   |
| `final_score`        | Computed at program close from all 12 weeks of assessments |
| `notes`              | Free-text field that can be edited at any time             |

The assignment specifies that predictions must be made at the **end of week 3**, so `certificate_issued` and `final_score` contain future information. Using them would cause **data leakage** and lead to unrealistically optimistic model performance.

## 3. What I did

### Baseline

A majority-class baseline has been identified, but model comparison has not been completed yet.

* Majority-class baseline accuracy: **~63.1%**

### How I split the data

I used an **80/20 train-validation split**, where 80% of the data was used for training and 20% was reserved for validation. The validation set was kept separate so that model performance could be measured on unseen data rather than on the same data used for training.

### Features

The current feature set includes demographic information, engagement metrics from the first three weeks, payment information, referral source, device type, mentor assignment, and the engineered features `signup_month` and `signup_dayofweek`.

### Models I tried

| Model                   | Accuracy | Precision | Recall | F1 | Notes                                             |
| ----------------------- | -------: | --------: | -----: | -: | ------------------------------------------------- |
| Majority-class baseline |   ~63.1% |         – |      – |  – | no model                                          |
| Logistic Regression     |  Trained |         – |      – |  – | first baseline model using preprocessing pipeline |

The Logistic Regression model has been trained successfully, but the evaluation metrics will be documented after the validation results are finalized.

## 6. Honesty section

### Things I did not understand

I understand the overall preprocessing workflow, but I still want a deeper understanding of how scikit-learn pipelines pass data between transformers and the classifier internally.

### Things I got wrong along the way

I initially thought the preprocessing pipeline was correct, but model training failed because some categorical columns contained `pd.NA` values. After debugging, I realized that scikit-learn expects missing values as `np.nan`, so I replaced the values and retrained the model successfully.
