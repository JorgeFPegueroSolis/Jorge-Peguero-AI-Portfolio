# Data Science (ITAI 2377)

## About the course

This course looks at data science for AI systems: where AI data comes from, how to prepare it for classic machine learning, deep learning and generative AI, how to engineer features and evaluate models, and how data pipelines, cloud platforms and AI agents fit in. Much of the work is done in groups, using real-world scenarios and mock interview panels.

## What I learned

- **How data science changed across AI paradigms**, from classic analytics to deep learning and generative AI.
- **AI data taxonomy, sources and infrastructure:** structured and unstructured data, data pipeline architectures.
- **Data preprocessing** for three settings: machine learning (cleaning, missing values, scaling), deep learning (images, text, time series, imbalanced and messy data) and generative AI (text cleaning and tokenization).
- **Feature engineering:** learning the techniques by dissecting a real example (Titanic survival).
- **Word embeddings:** encoding vs. embedding, and why the choice of embedding model matters.
- **Evaluating and optimizing models:** metric choice, cross-validation, regularization, tuning and decision thresholds, explained to non-technical stakeholders (fraud detection case).
- **Neural network data handling:** the "knobs" of an artificial neural network.
- **Enterprise data pipelines:** pipeline stages, orchestration with DAGs, idempotency and modularity, and separating storage from compute.
- **Cloud platforms for AI**, **data requirements for agentic systems** (the perceive, reason, act, learn loop) and **AI agents for data science**.

## Assignments

The assignment briefs below are the activities and group labs I worked on in class. The datasets used are in [Datasets/](Datasets/).

### Assignment briefs

Folder: [Assignment_Briefs/](Assignment_Briefs/)

| Module | Assignment | Type |
|---|---|---|
| 2 | [Data is the fuel for AI: understanding AI data types](Assignment_Briefs/Module02_Classroom_Activity_AI_Data_Types.md) | Classroom lab |
| 2 | [Data science round table: interview panel](Assignment_Briefs/Module02_Group_Lab_Interview_Panel.md) | Group lab |
| 3 | [Getting a feel for ML insights: data loading and simple analysis](Assignment_Briefs/Module03_Classroom_Activity_Data_Loading_and_Analysis.md) | Classroom lab |
| 3 | [Drawing insights from data: oil price decisions](Assignment_Briefs/Module03_Group_Project_Oil_Price_Decisions.md) | Group project |
| 4 | [Data preprocessing for deep learning](Assignment_Briefs/Module04_Classroom_Activity_DL_Preprocessing.md) | Classroom lab |
| 4 | [Fixing messy data for deep learning](Assignment_Briefs/Module04_Group_Project_Messy_Data_for_DL.md) | Group project |
| 5 | [Data preprocessing lab for generative AI](Assignment_Briefs/Module05_Group_Lab_GenAI_Preprocessing.md) | Group lab |
| 6 | [Feature engineering by example](Assignment_Briefs/Module06_Activity_Feature_Engineering_by_Example.md) | Activity |
| 6 | [Titanic: feature engineering through EDA](Assignment_Briefs/Module06_Group_Lab_Titanic_Feature_Engineering.md) | Group lab |
| 7 | [Embedding models: hands-on exercise](Assignment_Briefs/Module07_Hands_On_Embedding_Models.md) | Activity |
| 8 | [Fraud detection: optimizing models](Assignment_Briefs/Module08_Activity_Fraud_Detection.md) · [group version](Assignment_Briefs/Module08_Group_Lab_Fraud_Detection.md) | Activity and group lab |
| 9 | [Artificial neural networks: dialing the knobs](Assignment_Briefs/Module09_Classroom_Activity_ANN_Dialing_the_Knobs.md) | Classroom activity |
| 10 | [Classroom discussion: data pipelines](Assignment_Briefs/Module10_Classroom_Discussion.md) | Discussion |
| 10 | [Enterprise data pipeline round table: interview panel](Assignment_Briefs/Module10_Group_Lab_Data_Pipeline_Interview_Panel.md) | Group lab |

### Starter notebooks

Folder: [Starter_Notebooks/](Starter_Notebooks/)

- [Lab04_DL_Preprocessing_Data.ipynb](Starter_Notebooks/Lab04_DL_Preprocessing_Data.ipynb): preprocessing images, text and time series for deep learning.
- [Lab05_GenAI_Preprocessing_Starter_ITAI2377.ipynb](Starter_Notebooks/Lab05_GenAI_Preprocessing_Starter_ITAI2377.ipynb): preprocessing text for generative AI.

These are the notebooks provided for the labs. My completed versions were not saved in my course folder, so what is here is the starting point, not a finished solution.

## Data notes

All datasets used in the assignments are in [Datasets/](Datasets/):

| File | Used in |
|---|---|
| `Module03_Telco_Customer_Churn.csv` | Module 3 lab (data loading and analysis) |
| `Module03_Crude_Oil_WTI_Futures.csv`, `Module03_Nordic_American_Tankers_Stock.csv` | Module 3 group project (oil price decisions) |
| `Module05_BBC_News_Data.csv` | Module 5 lab (generative AI preprocessing) |
| `Module06_Titanic_Train.xlsx` | Module 6 group lab (feature engineering) |

The fraud detection lab uses the public [Credit Card Fraud Detection dataset on Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud), which is too large to include here.

## How to run

The notebooks run in Google Colab or Jupyter with `pandas`, `numpy`, `scikit-learn`, `matplotlib` and, for the deep learning lab, `tensorflow`:

```bash
pip install pandas numpy scikit-learn matplotlib tensorflow
```
