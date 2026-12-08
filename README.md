# Automated Fraud Detection ETL Pipeline in Alteryx

This project demonstrates the use of Alteryx Designer to build an automated ETL (Extract, Transform, Load) and data preparation pipeline for a machine learning task. The workflow ingests raw credit card transaction data, cleans it, performs feature engineering, and resolves severe class imbalance to create a model-ready dataset.

## Project Objective

The primary goal was to prepare the Kaggle Credit Card Fraud dataset for a predictive model. The raw dataset contains over 284,000 transactions but is highly imbalanced, with fraudulent transactions (Class '1') accounting for less than 0.2% of the data. This pipeline automates the entire pre-processing stage.

## Alteryx Workflow

Here is a snapshot of the final, automated workflow:

![Alteryx Workflow](images/workflow.png)

### Key Workflow Steps:

1.  **Extract & Clean**: Ingests `creditcard.csv` ([Kaggle Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), not included in the repo) and uses the **Data Cleansing** tool to remove whitespace, ensuring data quality.
2.  **Feature Selection**: The `Time` column is removed using a **Select** tool as it is not a useful predictor.
3.  **Feature Engineering (Normalization)**:
    * The `Amount` field has a wide distribution, which can skew ML models.
    * A **Summarize** tool finds the Min and Max transaction amounts.
    * An **Append Fields** tool joins these Min/Max values back to every row.
    * A **Formula** tool then creates a new `Normalized_Amount` column using the formula: `(Amount - Min) / (Max - Min)`.
4.  **Predictive Preparation (Oversampling)**:
    * The **Oversample Field** tool is used to correct the severe class imbalance.
    * It is configured to oversample the rare value **'1'** (fraud) until it constitutes **50%** of the final dataset.

## Final Result: A Balanced Dataset

The key outcome is a clean, feature-engineered dataset with a 50/50 class balance, ready for model training.

**Before Oversampling (Imbalanced):**

![Class distribution before oversampling](images/class-balance-before.png)

*Class '0': ~99.8%*
*Class '1': ~0.17%*

**After Oversampling (Balanced):**
![Class distribution after oversampling](images/class-balance-after.png)

## Limitations and Next Steps

- **Oversample after the split.** In this workflow oversampling runs on the full dataset. For a real model, split into train and test first and oversample only the training set; otherwise duplicated fraud rows leak into the test set and inflate the scores.
- **Use the right metric.** On data this imbalanced, judge models on precision, recall and PR-AUC, not accuracy.
- **Scale with training-set statistics.** Compute the Min and Max for `Normalized_Amount` on the training data only, for the same leakage reason.

## Files

| Path | Contents |
|---|---|
| `Fraud_Detection_Workflow.yxmd` | Alteryx Designer workflow |
| `images/` | Workflow canvas and class-balance results |

## Skills Demonstrated

* **ETL Pipeline Development**: Building an end-to-end, repeatable workflow.
* **Data Cleansing & Transformation**: Using tools like Data Cleansing, Select, and Formula.
* **Feature Engineering**: Creating a new, normalized feature to improve model performance.
* **Predictive Data Preparation**: Using the **Oversample Field** tool to solve class imbalance, a critical step in fraud analytics.
* **Workflow Automation**: Creating a single-click process to replace complex manual data preparation.
