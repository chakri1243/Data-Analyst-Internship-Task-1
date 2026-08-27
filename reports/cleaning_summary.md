# Task 1 – Data Cleaning and Preprocessing Summary

## Dataset

**Dataset:** Netflix Movies and TV Shows
**Original Dataset Size:** 8,807 rows × 12 columns

## Objective

The objective of this task was to clean and preprocess the raw Netflix dataset by identifying missing values, checking duplicate records, standardizing text values, converting date formats, validating data types, and preparing the dataset for further analysis.

## Data Cleaning Performed

### 1. Missing Values

Missing values were identified using Pandas `isnull().sum()`.

The following columns contained missing values:

* `director` – 2,634
* `cast` – 825
* `country` – 831
* `date_added` – 10
* `rating` – 4
* `duration` – 3

Missing values in `director`, `cast`, `country`, `rating`, and `duration` were replaced with **"Unknown"** to preserve the records.

The 10 missing values in `date_added` were retained as missing (`NaT`) because the original dataset did not contain date information for those records.

### 2. Duplicate Records

Duplicate rows were checked using Pandas `duplicated()` method.

**Duplicate rows found:** 0

Therefore, no records were removed for duplication.

### 3. Text Standardization

Text columns were checked and leading/trailing spaces were removed.

The `type` column was standardized so that category values were consistently represented as:

* `Movie`
* `TV Show`

### 4. Date Conversion

The `date_added` column was converted from text to a proper datetime data type.

**Final data type:** `datetime64[us]`

The 10 genuinely missing dates remained as `NaT`.

### 5. Column Names

Column names were checked and standardized using lowercase letters and underscores.

The column names were already clean and consistent, so no major changes were required.

### 6. Data Type Validation

The data types of all columns were checked.

* `release_year` was correctly stored as an integer.
* `date_added` was correctly converted to datetime.
* Text-based fields were retained as string values.
* `duration` was retained as text because it contains both minute and season information, such as `90 min` and `2 Seasons`.

## Final Dataset

After preprocessing, the dataset contains:

**8,807 rows × 12 columns**

Final validation showed:

* Duplicate rows: **0**
* Missing categorical values: **0**
* Genuine missing `date_added` values: **10**
* `date_added`: Proper datetime format
* `release_year`: Integer data type
* Text columns: String data type

## Output

The cleaned dataset was exported as:

`netflix_cleaned.csv`

The cleaned file is ready for further data analysis and visualization.
