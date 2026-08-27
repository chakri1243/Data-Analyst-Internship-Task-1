# 📊 Data Analyst Internship – Task 1
## Data Cleaning and Preprocessing

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Task-Completed-success)

---

## 📌 Project Overview

This project is part of my **Data Analyst Internship**.

The objective of Task 1 is to clean and preprocess a raw dataset using **Python and Pandas**. The Netflix Movies and TV Shows dataset was selected for this task.

The dataset was inspected and cleaned for:

- Missing values
- Duplicate records
- Inconsistent text values
- Date formatting
- Column names
- Data types
- Overall data quality

The final cleaned dataset is prepared for further analysis and visualization.

---

## 🎯 Objective

The main objectives of this task are:

1. Identify missing values.
2. Handle missing values appropriately.
3. Check and remove duplicate records if present.
4. Standardize text values.
5. Convert date columns into a consistent format.
6. Clean and standardize column names.
7. Check and correct data types.
8. Perform final data validation.
9. Export the cleaned dataset.

---

## 🛠️ Tools and Technologies

- **Python**
- **Pandas**
- **Jupyter Notebook**
- **CSV Dataset**

---

## 📂 Dataset

### Dataset Used

**Netflix Movies and TV Shows**

The dataset contains information about movies and TV shows available on Netflix.

### Original Dataset Size

- **Rows:** 8,807
- **Columns:** 12

### Dataset Columns

| Column | Description |
|---|---|
| `show_id` | Unique identifier for each title |
| `type` | Movie or TV Show |
| `title` | Title of the movie or show |
| `director` | Director name |
| `cast` | Cast members |
| `country` | Country of production |
| `date_added` | Date added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating |
| `duration` | Movie duration or number of seasons |
| `listed_in` | Genre/category |
| `description` | Description of the title |

---

# 🧹 Data Cleaning Process

## 1. Missing Value Analysis

Missing values were identified using:

```python
df.isnull().sum()
