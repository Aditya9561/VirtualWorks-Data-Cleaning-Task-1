# Data Cleaning & Structural Validation

**VirtualWorks Data Analytics Internship – Task 1**

## Project Overview

This project focuses on cleaning and validating a synthetic retail orders dataset provided in the VirtualWorks Task 1 Project Files.

The objective is to identify data quality issues, standardize inconsistent values, handle missing and invalid data, and document the cleaning process.

## Dataset Information

- **Source:** VirtualWorks Task 1 Project Files
- **File:** `retail_orders_raw.csv`
- **Original records:** 1,251
- **Columns:** 13

## Files Included

| File | Description |
|---|---|
| `retail_orders_raw.csv` | Original, unchanged dataset |
| `retail_orders_clean.csv` | Cleaned dataset |
| `cleaning_starter.ipynb` | Python notebook containing the cleaning and validation work |
| `cleaning_workbook_template.xlsx` | Workbook containing the data dictionary, cleaning log, validation, raw data and cleaned data |

## Cleaning Process

1. Profiled the original dataset.
2. Identified and removed 37 exact duplicate rows.
3. Standardized date formats, text, city names, categories and payment methods.
4. Converted unit prices and discounts into numeric formats.
5. Identified missing values and retained them where filling would require guessing.
6. Marked invalid quantity and rating values as missing.
7. Checked data ranges and duplicate order IDs.
8. Recorded cleaning operations and validation results.

## Validation Results

| Check | Result |
|---|---|
| Exact duplicate rows | 0 |
| Cleaned records | 1,214 |
| Columns | 13 |
| Duplicate order IDs | 3 IDs involving 6 records – flagged for manual review |
| Invalid quantities | 18 marked missing |
| Invalid ratings | Marked missing |

**Note:** The three duplicate order IDs have conflicting order details. They were retained and documented because the correct records could not be established from the available dataset.

## Tools Used

- Python
- Pandas
- Jupyter Notebook
- Microsoft Excel
- GitHub

## Conclusion

The dataset was cleaned and standardized, exact duplicate rows were removed, and validation checks were performed. Remaining data-quality issues were documented transparently in the cleaning log and validation sheet.
