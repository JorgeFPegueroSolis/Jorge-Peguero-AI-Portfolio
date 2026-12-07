# Machine Learning (ITAI 1371)

## About the course

This course covers the full machine learning workflow: preparing data, choosing and training models, measuring them honestly, and using them responsibly. It is hands-on, with a lab in every module and a final project that puts everything together.

## What I learned

- **Tools and workflow:** the Python data stack, Colab, and the steps of a machine learning project from data to deployment. Supervised vs. unsupervised learning.
- **Exploratory data analysis (EDA):** summary statistics, distributions, correlation, standard deviation and variance.
- **Data preparation and feature engineering:** missing values, encoding, scaling, and splitting data without leakage.
- **Regression and classification:** linear and logistic regression, cost functions, gradient descent.
- **Model evaluation:** metrics for regression and classification, and cross-validation.
- **Bias and variance:** underfitting, overfitting and regularization.
- **Ensemble methods:** bagging, boosting, random forests and stacking.
- **Unsupervised learning:** K-means clustering and PCA.
- **Hyperparameter tuning and AutoML:** grid, random and Bayesian search, and AutoGluon.
- **Ethics, fairness and bias** in machine learning.

## Assignments

### Labs

Folder: [Labs/](Labs/). Each lab is a notebook with my code and outputs.

| Module | Topic | File |
|---|---|---|
| 2 | Machine learning tools and development environment | [notebook](Labs/ITAI_1371_ML_module2_Machine_Learning_Tools_Essential_Development_Tools.ipynb) |
| 3 | ML workflow and learning types | [notebook](Labs/ITAI_1371_ML_module_3_ML_workflow_and_learning_types.ipynb) |
| 4 | Exploratory data analysis | [notebook](Labs/ITAI_1371_ML_module_4_Exploratory_Data_Analysis.ipynb) |
| 5 | Data preparation | [notebook](Labs/ITAI_1371_ML_Module_5_Data_Preparation.ipynb) |
| 6 | Regression and classification | [notebook](Labs/ITAI_1371_ML_Module_6_Regression_and_classification.ipynb) |
| 7 | Better model evaluation: confusion matrix, precision, recall, cross-validation | [notebook](Labs/L07_Jorge_Peguero_ITAI1371.ipynb) |
| 10 | Unsupervised learning: K-means and PCA | [notebook](Labs/ITAI_1371_ML_Module_10_-_Unsupervised_Learning_K-means_and_PCA_COMPLETE.ipynb) |
| 11 | Hyperparameters and AutoML | [notebook](Labs/ITAI_1371_ML_Module_11_Hyperparameters_and_AutoML_COMPLETE.ipynb) |
| Extra | Linear regression | [notebook](Labs/lienarregression.ipynb) |
| Extra | Standard deviation and variance | [notebook](Labs/StdDevVariance_Jorge_Peguero_ITAI1372.ipynb) |

### Midterm: EDA and data preparation

Folder: [Midterm/](Midterm/)

- [Midterm_EDA_Jorge_Peguero_final.ipynb](Midterm/Midterm_EDA_Jorge_Peguero_final.ipynb): the final version of my exploratory analysis and data preparation.
- [Midterm_EDA_DataPrep_v2.ipynb](Midterm/Midterm_EDA_DataPrep_v2.ipynb): an earlier version.

### Final project: predicting medical costs

Folder: [Final_Project/](Final_Project/)

**Problem:** predict the annual medical cost of a person from their data, which includes missing values.

**Approach:** EDA, cleaning, cross-validation, hyperparameter tuning, and a Bayesian stacking ensemble. The test set was used only once at the end. A data-leakage bug made my early scores look too good. I found it, fixed it, and from then on I protected the test set.

**Result:** R² of about 0.88 on the untouched test set.

| File | What it is |
|---|---|
| [FinalEXAM_Jorge_Peguero_ITAI1371.ipynb](Final_Project/FinalEXAM_Jorge_Peguero_ITAI1371.ipynb) | Code |
| [FinalExam_Jorge_Peguero_ITAI1371.pdf](Final_Project/FinalExam_Jorge_Peguero_ITAI1371.pdf) | Written report |
| [FinalExam_Presentation_Jorge_Peguero_ITAI1371.pdf](Final_Project/FinalExam_Presentation_Jorge_Peguero_ITAI1371.pdf) | Presentation |
| [ModelDiscussionGuidelines_Jorge_Peguero_ITAI1371.xlsx](Final_Project/ModelDiscussionGuidelines_Jorge_Peguero_ITAI1371.xlsx) | Model discussion |
| [data/](Final_Project/data/) | Original dataset and my train, validation and test splits |

## How to run

Open the notebook in Google Colab or Jupyter. The final project needs `pandas`, `numpy`, `scikit-learn`, `seaborn` and `matplotlib`:

```bash
pip install pandas numpy scikit-learn seaborn matplotlib
```

## Data notes

The final project data is in `Final_Project/data/`. `medical_cost_with_additional_missing_values.csv` is the original data, and `final_train_JP.csv`, `final_val_JP.csv` and `final_test_JP.csv` are the splits I created. The lab notebooks use public or course-provided datasets and load them inside the notebook.

Labs for modules 7, 8, 9 and 12 are not included because I only have the blank templates for them.
