# Part 1 - Data Cleaning and Exploratory Data Analysis

## Project Title

Smart Procurement Analytics: Data Cleaning and Exploratory Data Analysis

---

## Project Objective

The goal of this project is to clean the procurement and supply chain dataset, analyze the data, identify data quality issues, create visualizations, and prepare a cleaned dataset for machine learning models in later parts of the capstone project.

---

## Dataset

Dataset Name:
DataCo Supply Chain Dataset

Source:
Kaggle

Rows:
180,519

Columns:
53

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# Task 1 - Load and Explore Dataset

Completed:

- Loaded CSV dataset
- Displayed first five rows
- Displayed dataset shape
- Displayed column names
- Displayed data types
- Displayed dataset information

Purpose:

To understand the dataset before cleaning.

---

# Task 2 - Missing Value Analysis

Completed:

- Counted missing values
- Calculated missing percentage
- Identified columns having more than 20% missing values
- Filled numeric columns having less than 20% missing values using median

Reason for using Median:

Median is less affected by outliers than mean, so it is better for replacing missing numeric values.

---

# Task 3 - Duplicate Detection

Completed:

- Checked duplicate rows
- Removed duplicate rows
- Compared dataset before and after duplicate removal
- Compared missing value percentage before and after

Result:

No duplicate rows were found in this dataset.

---

# Task 4 - Data Type Correction

Completed:

- Converted date columns into datetime format
- Converted repeated text columns into category data type
- Compared memory usage before and after conversion

Reason:

Category data type reduces memory usage and improves performance.

---

# Task 5 - Descriptive Statistics

Completed:

- Generated descriptive statistics
- Calculated skewness for all numeric columns
- Identified the highest absolute skewed column

Skewness Explanation:

Positive Skew:
The right side of the distribution is longer.

Negative Skew:
The left side of the distribution is longer.

---

# Task 6 - Outlier Detection

Completed:

- Selected two numeric columns
- Used IQR method
- Calculated number of outliers
- Did not remove outliers

Reason:

Some outliers may represent real business transactions.

---

# Task 7 - Data Visualization

Created and saved:

- Line Plot
- Bar Chart
- Histogram
- Scatter Plot
- Box Plot

All charts are stored inside the charts folder.

---

# Task 8 - Correlation Analysis

Completed:

- Generated correlation matrix
- Created correlation heatmap
- Identified strongest correlated variables

Correlation vs Causation:

Correlation shows a relationship between two variables.

It does not prove that one variable causes another variable.

---

# Task 9 - Advanced Analysis

Completed:

1. Compared median imputation for two most skewed columns

2. Compared Pearson and Spearman correlation for three numeric column pairs

3. Performed grouped aggregation using:

- Mean
- Standard Deviation
- Count

---

# Task 10 - Save Cleaned Dataset

Completed:

Saved cleaned dataset as

cleaned_data.csv

inside the cleaned_data folder.

---

## Project Folder Structure

part1/

│

├── data/

│ └── DataCoSupplyChainDataset.csv

│

├── cleaned_data/

│ └── cleaned_data.csv

│

├── charts/

│ ├── line_plot.png

│ ├── bar_chart.png

│ ├── histogram.png

│ ├── scatter_plot.png

│ ├── box_plot.png

│ └── correlation_heatmap.png

│

├── Part1_Procurement_Data_Cleaning_and_EDA.ipynb

└── README.md

---

## Conclusion

The dataset was cleaned and analyzed successfully.

Missing values, duplicate records, data types, outliers, skewness, correlations, and visualizations were completed.

The cleaned dataset is ready to be used in Part 2 for regression and classification machine learning models.
"# Smart-procurement-analytics-capstone" 
"# Smart-procurement-analytics-capstone" 
