# LOG.md

## Day 1

**Date:** 11/08/2026
**Time spent:** 1.5 hours

### What I did

* Created a Python virtual environment (`.venv`) and activated it in Git Bash.
* Installed the project dependencies from `requirements.txt`.
* Opened the project in VS Code and configured the Jupyter notebook environment.
* Loaded both `cohort_train.csv` and `cohort_holdout.csv` using pandas.
* Inspected the dataset.
* Identified the target column as **`completed_course`**.
* Identified the problem as a classification problem.
* Calculated the class distribution of the target variable.
* Checked the number of missing values in every column.
* Read the complete `DATA_DICTIONARY.md` file to understand when each feature becomes available.
* Identified data leakage columns that should not be used for prediction.

### Problems encountered

* None

### Hints Opened

* None

### AI tools Used

* Used GPT for generating the Log and Report files in markdown format.

## Day 2

**Date:** 12/08/2026
**Time spent:** 1.5 hours

### What I set out to do

Continue cleaning the dataset by checking duplicates, normalizing categorical values, and preparing the data for modeling.

### What I actually did

* Checked missing values across all remaining columns.
* Detected exact duplicate rows and duplicate signup-style records.
* Normalized categorical columns such as `city_tier`, `education`, `device`, and `has_mentor`.
* Parsed the `signup_date` column and created `signup_month` and `signup_dayofweek`.
* Removed exact duplicate rows and saved the cleaned dataset as `cohort_train_clean.csv`.

### What went wrong / where I got stuck

The date column had multiple formats, and many values initially became `NaT` during parsing. I was also unsure whether similar signup records should be removed.

### How I got unstuck

I standardized the date parsing approach, verified the parsed values manually, and removed only exact duplicate rows rather than similar learner records.

### Hints opened

* None

### AI tools used today

* Used ChatGPT to understand duplicate detection, categorical normalization, and date parsing behavior.

## Day 3

**Date:** 13/08/2026
**Time spent:** 2 hours

### What I set out to do

Build the first machine learning baseline model using the cleaned dataset.

### What I actually did

* Loaded the cleaned training dataset.
* Separated features (`X`) and target (`y`).
* Split the data into training and validation sets using an 80/20 split.
* Identified numeric and categorical feature columns.
* Built preprocessing pipelines using median imputation for numeric columns and most-frequent imputation with one-hot encoding for categorical columns.
* Combined preprocessing and Logistic Regression into a single scikit-learn `Pipeline`.
* Trained the first baseline Logistic Regression model and evaluated it on the validation set.

### What went wrong / where I got stuck

Model training failed because some categorical columns contained `pd.NA` values, which caused a `boolean value of NA is ambiguous` error inside scikit-learn.

### How I got unstuck

I replaced `pd.NA` values with `np.nan`, rebuilt the preprocessing pipeline, and retrained the model successfully.

### Hints opened

* None

### AI tools used today

* Used ChatGPT to debug the `pd.NA` error, explain preprocessing pipelines, and verify the train/validation workflow.

