# Getting a Feel for ML Insights

# Data Loading and Simple Analysis

## Objective

The purpose of this lab is to practice **loading data into Python**, performing **basic exploratory analysis**, and **interpreting results**. By the end of this lab, you should be able to:

- Import and inspect a dataset.
    
- Generate summary statistics.
    
- Interpret descriptive analysis results.
    

## Part 1: Data Loading

### Download: 

# [WA_Fn-UseC_-Telco-Customer-Churn.csv](https://eagleonline.hccs.edu/courses/341003/files/91335427?wrap=1 "WA_Fn-UseC_-Telco-Customer-Churn.csv")[Download WA_Fn-UseC_-Telco-Customer-Churn.csv](https://eagleonline.hccs.edu/courses/341003/files/91335427/download?download_frd=1)

### Code

import pandas as pd

# Load dataset (replace 'filename.csv' with your file path)  
data = pd.read_csv("filename.csv")

# Display first 5 rows  
print(data.head())

### Description

- `pandas` is imported for handling tabular data.
    
- `pd.read_csv()` reads the dataset from a CSV file into a DataFrame.
    
- `head()` shows the first 5 rows to get an initial look at the dataset.
    

### Interpretation

Look at the columns and values.

- What type of data does each column hold (numerical, categorical, text)?
    
- Are there any missing or unusual values?
    

---

## Part 2: Basic Information About the Dataset

### Code

`# Check dataset shape print("Shape:", data.shape) # Get column data types and missing values print(data.info())`

### Description

- `.shape` shows the number of rows and columns.
    
- `.info()` displays column names, data types, and missing value counts.
    

### Interpretation

- How many rows and columns are there?
    
- Are there columns with missing data that may need cleaning?
    

---

## Part 3: Descriptive Statistics

### Code

`# Summary statistics for numerical columns print(data.describe())`

### Description

- `.describe()` calculates common statistics such as mean, standard deviation, minimum, maximum, and quartiles for numeric columns.
    

### Interpretation

- What is the average value for each numeric column?
    
- Which column has the largest spread (standard deviation)?
    
- Are there any outliers (values much higher or lower than most others)?
    

---

## Part 4: Simple Analysis – Value Counts

### Code

`# Frequency counts for a categorical column (replace 'ColumnName') print(data['ColumnName'].value_counts())`

### Description

- `.value_counts()` shows how often each category appears.
    

### Interpretation

- Which category is most common?
    
- Does the distribution seem balanced or skewed?

