# Data Cleaning and Preprocessing Project

## Overview

This project focuses on **data cleaning and preprocessing**, which are essential steps before performing data analysis or building machine learning models. The notebook demonstrates cleaning techniques on two real-world datasets:

1. **Airbnb NYC 2019 Dataset (AB_NYC_2019.csv)**
2. **YouTube Category Dataset (CA_category_id.json)**

The goal is to improve data quality by handling missing values, removing duplicates, standardizing formats, detecting outliers, and preparing datasets for further analysis.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* JSON Processing
* Jupyter Notebook

---

# Dataset 1: Airbnb NYC 2019

## Objective

Clean and preprocess Airbnb listing data from New York City to ensure consistency and reliability for future analysis.

## Data Cleaning Steps

### 1. Data Inspection

* Examined dataset shape
* Checked data types
* Identified missing values
* Reviewed dataset information

### 2. Handling Missing Values

* Replaced missing property names with `"Unknown"`
* Replaced missing host names with `"Unknown"`
* Filled missing `reviews_per_month` values using the median

### 3. Removing Duplicates

* Detected duplicate records
* Removed duplicate entries

### 4. Standardizing Column Names

* Converted column names to lowercase
* Replaced spaces with underscores

### 5. Date Conversion

* Converted `last_review` column into datetime format

### 6. Outlier Detection and Removal

* Visualized outliers using boxplots
* Applied the Interquartile Range (IQR) method
* Removed extreme price values

### 7. Exporting Cleaned Data

* Saved cleaned dataset as:

```text
cleaned_AB_NYC_2019.csv
```

---

# Dataset 2: YouTube Category Dataset

## Objective

Clean and organize YouTube category metadata extracted from a JSON file.

## Data Cleaning Steps

### 1. JSON Data Extraction

* Loaded category data from JSON
* Extracted:

  * Category ID
  * Category Title
  * Assignable Status

### 2. Data Inspection

* Checked dataset structure
* Identified missing values
* Detected duplicates

### 3. Duplicate Removal

* Removed duplicate records

### 4. Missing Value Handling

* Replaced missing values with `"Unknown"`

### 5. Text Standardization

* Removed extra spaces
* Applied title case formatting to category names

### 6. Data Type Conversion

* Converted category IDs to numeric format

### 7. Validation

* Reviewed dataset information
* Generated summary statistics

---

## Project Structure

```text
├── Oasis2.ipynb
├── AB_NYC_2019.csv
├── cleaned_AB_NYC_2019.csv
├── CA_category_id.json
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/data-cleaning-project.git
```

### Navigate to the Project Folder

```bash
cd data-cleaning-project
```

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook Oasis2.ipynb
```

Run all cells sequentially to perform the complete data cleaning workflow.

---

## Key Learning Outcomes

* Data quality assessment
* Missing value treatment
* Duplicate detection and removal
* Data standardization techniques
* Outlier detection using IQR
* Date and numeric data conversion
* JSON data processing with Python
* Preparing datasets for analytics and machine learning

---

## Future Improvements

* Automated preprocessing pipeline
* Advanced outlier detection methods
* Data validation reports
* Feature engineering
* Integration with machine learning workflows

---

## Author

Developed as part of a Data Cleaning and Preprocessing project using Python and Jupyter Notebook.
