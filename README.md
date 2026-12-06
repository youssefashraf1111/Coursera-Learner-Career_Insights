# Learner Career Insights: Who Is Ready for a Job Change After Data Science Training?

A data-cleaning, optimization and exploratory analysis of **19,158 learners** of a data-science training program (HR analytics). The project answers three questions:

1. **Is the data reliable?** Types, duplicates, missing values and invalid values are audited on the raw data.
2. **Can the dataset be made much lighter without losing information?** Yes: memory drops from 10.5 MB to 0.43 MB (**96%**), validated with assertions.
3. **Who is looking for a new job?** The job-change rate is compared across learner segments, with a closer look at senior learners at large companies.

The full write-up, with charts and recommendations, is in **[Coursera_Learner_Career_Insights_Report.pdf](Coursera_Learner_Career_Insights_Report.pdf)**. The analysis itself is in **[HR_job_change_analysis.ipynb](HR_job_change_analysis.ipynb)**, saved with its outputs so it can be read directly on GitHub.

![Job-change rate by learner segment](images/job_change_by_segment.png)

## Key results

| Finding | Result |
|---|---|
| Learners analysed | 19,158 rows x 14 columns |
| Duplicates | 0 fully duplicated rows, 0 repeated IDs (49 rows repeat another learner's profile; kept and flagged) |
| Memory | 10.5 MB to 0.43 MB (96% reduction), no information lost |
| Missing values | Handled per column type; no rows dropped |
| Overall job-change rate | 24.9% |
| Learners in cities with development index < 0.70 | 51.0% (vs 16.8% for index >= 0.90) |
| Learners with no company type on record | 38.8% (vs 18.4% with a company) |
| Junior learners (0-2 years of experience) | 38.4% (vs 17.4% for 10+ years) |
| Senior learners (10+ years) at companies with 1,000+ employees | 2,201 learners (11.5%), job-change rate 13.3% |

## Method in short

- **Audit before changing anything:** duplicates, ID uniqueness, numeric ranges, valid category lists and logical consistency are checked on the raw data.
- **Type optimization:** ordinal columns become ordered categoricals, two-factor columns become booleans, nominal columns become categoricals, and integers and floats are downcast. Assertions confirm that no values changed. Ordered categoricals also make range filters such as "10+ years of experience" correct.
- **Missing values:** nominal columns (gender, major discipline, company type) get an explicit `Unknown` category; ordinal columns stay empty so no value is invented.
- **Segment analysis:** job-change rate by experience, city development index, university enrollment and company type, compared with the overall rate.

## Data

The data is the public Kaggle dataset **"HR Analytics: Job Change of Data Scientists"** (19,158 rows, 14 columns), saved locally as `customer_train.csv`. The file is not included in this repository. To reproduce the analysis, download it from Kaggle (check the license on the dataset page) and place it next to the notebook.

Column meanings: `student_id` (unique learner ID), `city`, `city_development_index` (0 to 1), `gender`, `relevant_experience`, `enrolled_university`, `education_level`, `major_discipline`, `experience` (years), `company_size`, `company_type`, `last_new_job` (years since the previous job), `training_hours`, `job_change` (1 = looking for a new job, 0 = not).

## How to run

Python 3.11 or newer is required.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# put customer_train.csv in this folder, then:
jupyter notebook HR_job_change_analysis.ipynb
```

The notebook writes two files when it finishes: `customer_clean.csv` (all 19,158 learners) and `senior_learners_large_companies.csv` (2,201 learners). The results above were produced with pandas 3.0; memory figures depend on the pandas version and its string type, so they can differ slightly on older versions.

## Limitations

- The comparisons are **descriptive, not causal**: a higher job-change rate in a segment does not show why learners in it want to move.
- "No current company on record" means the company type is missing (6,140 learners). A company size is recorded for 780 of them, so this label is an approximation and not proof that a learner is unemployed.
- About 31% of rows have no company size and 32% have no company type, so every comparison involving company information leaves part of the data out or groups it as `Unknown`.
- 984 learners (5.1%) have training hours above the 186-hour fence. They were kept because long training is plausible and the column is not used for filtering.
- The data is one public snapshot, so the rates should not be read as a general statement about all data-science learners.
