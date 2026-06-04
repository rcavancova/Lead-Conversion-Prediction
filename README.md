# Lead Conversion Prediction (ExtraaLearn)

Supervised classification project predicting which EdTech leads are most likely to convert into paying customers, so that the sales and marketing teams can prioritise their outreach.

> Project completed as part of the **MIT IDSS — AI and Data Science** professional certificate program.

## Problem

ExtraaLearn, an early-stage EdTech startup, generates a large volume of leads through its digital channels but can only follow up with a fraction of them. The goal is to:

1. Predict the probability that a lead converts.
2. Identify the factors that most influence conversion, to guide acquisition and nurturing strategy.

## Data

- **4,612 leads × 17 features** (lead source, website/app activity, profile completeness, occupation, interaction history, etc.).
- Target: `status` — whether the lead converted (binary).
- *The dataset is course-provided and is not redistributed here. See [`data/README.md`](data/README.md).*

## Approach

- Exploratory data analysis (univariate + bivariate) and treatment of categorical variables (label/one-hot encoding).
- **Decision Tree** baseline, then analysis of overfitting and **cost-complexity pruning**.
- **Random Forest** model, followed by **hyperparameter tuning** to optimise for recall (the business cost of missing a convertible lead is higher than a false positive).
- Model interpretation via **feature importance**.

## Results

- Tuned Random Forest reached **~81% accuracy** on the test set, with recall prioritised to capture as many true conversions as possible.
- The unpruned Decision Tree hit 100% training accuracy (clear overfitting), which motivated the pruning/tuning steps.
- Most influential drivers of conversion: time spent on the website, profile completion, and whether the first interaction was through the website (vs. other channels) — translated into concrete recommendations on where to focus acquisition spend.

## Stack

`Python` · `pandas` · `NumPy` · `scikit-learn` (DecisionTreeClassifier, RandomForestClassifier) · `matplotlib` · `seaborn`

## Run it

```bash
pip install -r requirements.txt
# place ExtraaLearn.csv in data/ then:
jupyter notebook lead_conversion_prediction.ipynb
```
