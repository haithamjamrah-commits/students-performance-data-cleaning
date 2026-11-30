![Students Performance Data Cleaning](file_00000000f2448211aaf807e55515984d.png)
# Students Performance in Exams – Data Cleaning Project

## 1. Project Overview

This project focuses on cleaning and preparing a student performance dataset using **Python** and **Pandas**.

The original dataset was intentionally modified to introduce common data quality issues. The main objective is to identify these issues, apply appropriate cleaning techniques, and produce a clean and reliable dataset ready for further analysis.

## 2. Dataset Source

- **Dataset Name:** Students Performance in Exams
- **Source:** Kaggle
- **Original Dataset:** [Students Performance in Exams – Kaggle](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)

The original dataset contains 1,000 student records and 8 columns.

### Dataset Features

The dataset includes the following information:

1. **gender:** Student's gender.
2. **race/ethnicity:** Student's group.
3. **parental level of education:** Parent's education level.
4. **lunch:** Lunch type.
5. **test preparation course:** Test preparation status.
6. **math score:** Mathematics exam score.
7. **reading score:** Reading exam score.
8. **writing score:** Writing exam score.

## 3. Project Objectives

The main objectives of this project are:

- Inspect and understand the dataset.
- Identify missing values and duplicate records.
- Detect inconsistent text values.
- Identify incorrect data types.
- Detect invalid and extreme score values.
- Apply appropriate data cleaning techniques.
- Validate the cleaned dataset.
- Export the final cleaned data to a CSV file.

## 4. Data Problems Introduced

To practice data cleaning, several issues were intentionally introduced into the original dataset:

- **Missing Values:** Empty cells in different columns.
- **Duplicate Records:** Repeated rows added to the dataset.
- **Inconsistent Text:** Extra spaces and inconsistent letter capitalization.
- **Incorrect Data Types:** Score columns containing text instead of numeric values.
- **Non-numeric Values:** Text entries in exam score columns.
- **Invalid Scores:** Values outside the valid score range of 0–100.
- **Extreme Values:** Unusually large score values.

After introducing these issues, the modified dataset contained:

- **Rows:** 1,010
- **Columns:** 8

## 5. Data Cleaning Process

The cleaning process was performed using Pandas in a Jupyter Notebook.

The following steps were applied:

### Step 1: Data Inspection

Examining the dataset using:

- `head()`
- `shape`
- `info()`
- `describe()`

### Step 2: Missing Values

Detecting and handling missing values in the dataset.

### Step 3: Duplicate Records

Identifying and removing duplicate rows.

### Step 4: Text Standardization

Cleaning inconsistent text values by removing extra spaces and standardizing letter capitalization.

### Step 5: Data Type Conversion

Converting the exam score columns into appropriate numeric data types.

### Step 6: Invalid Values

Identifying and handling non-numeric, invalid, and out-of-range scores.

### Step 7: Final Validation

Checking the dataset again to verify that the cleaning process was successful.

## 6. Final Results

After completing the cleaning process, the final dataset was validated.

### Final Dataset Summary

- **Total Rows:** 1,000
- **Total Columns:** 8
- **Missing Values:** 0
- **Duplicate Rows:** 0
- **Numeric Score Columns:** 3
- **Valid Score Range:** 0–100

The final dataset contains 1,000 rows and 8 columns, with no missing values or duplicate rows.

## 7. Project Files

The repository contains the following files:

- **StudentsPerformance.csv**  
  The original dataset downloaded from Kaggle.

- **dirty_data.csv**  
  The dataset after intentionally introducing data quality issues.

- **data_cleaning.ipynb**  
  The Jupyter Notebook containing the data inspection and cleaning process.

- **clean_data.csv**  
  The final cleaned dataset.

- **README.md**  
  Project documentation.

## 8. Tools and Technologies

The following tools and technologies were used:

- **Python:** Programming language.
- **Pandas:** Data manipulation and cleaning.
- **Jupyter Notebook:** Writing and executing the cleaning code.
- **Visual Studio Code:** Development environment.
- **GitHub:** Project hosting and version control.

## 9. Conclusion

This project demonstrates a practical data cleaning workflow using Python and Pandas.

By intentionally introducing data quality issues, inspecting the dataset, applying appropriate cleaning techniques, and validating the results, the project highlights the importance of preparing reliable data before performing further analysis.

---

**Project Name:** Students Performance in Exams – Data Cleaning

**Repository Name:** `students-performance-data-cleaning`
