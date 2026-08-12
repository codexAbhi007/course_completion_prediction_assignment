# Report — Course Completion Predictor

**Name:** Abhirup Ghosh
**Dates worked:** 11/08/2026 – 12/08/2026
**Total hours:** ~4 hours
**Video walkthrough:**

## 1. Objective

The objective of this project is to predict whether a learner will complete a 12-week online skills program using information available by the end of week 3. During the first two working sessions, I explored the dataset, measured the completion rate, identified missing values, and cleaned the data so that it is suitable for machine learning. The most important finding so far is that several columns contain information that becomes available only after the course has ended, so they must be excluded to avoid data leakage.

## 2. The Data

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

## 6. Honesty section

### Things I did not understand

I understand the concept of data leakage and why future information must be removed, but I have not yet measured how much it changes model performance in practice. I was also unsure how aggressively date values should be normalized when multiple formats are present.

### Things I got wrong along the way

I initially thought `certificate_issued` could be treated like an ordinary feature. After reading the data dictionary carefully, I realized that it is populated after the course ends and therefore must be excluded from the model. I also initially treated similar signup records as duplicates before realizing that only **exact duplicate rows** should be removed at this stage.
