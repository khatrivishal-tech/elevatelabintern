# Task 1 - Data Cleaning and Preprocessing

## Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset using Python. The objective is to understand raw data, handle missing values, encode categorical variables, scale numerical features, detect outliers, and visualize the processed data.

## Dataset Information
- **Dataset:** Titanic Dataset
- **Total Rows:** 891
- **Original Columns:** 12
- **Final Encoded Columns:** 13

## Technologies and Libraries Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Tasks Performed

### 1. Data Exploration
- Loaded the Titanic dataset using Pandas.
- Examined dataset shape, columns, and data types.
- Identified missing values using `isnull()`.

### 2. Handling Missing Values
- Filled missing Age values using median imputation.
- Filled missing Embarked values using mode imputation.
- Dropped Cabin because approximately 77% of its values were missing.

### 3. Categorical Data Encoding
- Converted Sex into binary numerical values:
  - Male = 0
  - Female = 1
- Applied One-Hot Encoding to the Embarked column.

### 4. Feature Scaling
Implemented two scaling techniques:

**Normalization (MinMaxScaler)**
- Scaled Age and Fare values into the range 0 to 1.

**Standardization (StandardScaler)**
- Transformed Age and Fare values to have approximately zero mean and unit standard deviation.

### 5. Outlier Detection and Treatment
- Used boxplots to visualize potential outliers.
- Applied the Interquartile Range (IQR) method.
- Used capping to limit extreme values in Age and Fare.
- Preserved all 891 rows.

### 6. Data Visualization
Generated the following visualizations:
- Age Distribution After Preprocessing
- Fare Distribution After Preprocessing
- Numerical Feature Correlation Heatmap

## Project Results

| Description | Result |
|---|---:|
| Original Rows | 891 |
| Original Columns | 12 |
| Encoded Columns | 13 |
| Missing Values After Imputation | 0 |
| Rows After Outlier Capping | 891 |

### Outlier Capping Results

| Feature | Maximum Before | Maximum After |
|---|---:|---:|
| Age | 80.00 | 54.50 |
| Fare | 512.33 | 65.63 |

## Project Structure

```text
Task-1-Data-Cleaning-Preprocessing/
│
├── Titanic-Dataset.csv
├── Task_1_Data_Preprocessing.ipynb
├── age_distribution.png
├── fare_distribution.png
├── correlation_heatmap.png
└── README.md
```

## Key Learnings
- Understanding and exploring datasets.
- Handling missing numerical and categorical values.
- Applying categorical encoding techniques.
- Understanding normalization and standardization.
- Detecting and treating outliers using IQR.
- Visualizing data using Matplotlib and Seaborn.

## Conclusion
Successfully completed the data cleaning and preprocessing workflow on the Titanic dataset. This project provided practical experience with essential preprocessing techniques used in Machine Learning.