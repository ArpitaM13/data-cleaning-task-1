
# Data Cleaning and Preprocessing - Task 1

## Dataset

Customer Personality Analysis Dataset

## Tools Used

- Python
- Pandas
- NumPy
- Google Colab

## Dataset Overview

The original dataset contained 2,240 rows and 29 columns.

## Data Cleaning Performed

### Missing Values

The Income column contained 24 missing values. These values were replaced using median imputation.

### Duplicate Records

The dataset was checked for duplicate rows. No duplicate records were found.

### Column Standardization

Column names were standardized using lowercase letters and underscores to improve consistency and readability.

### Date Formatting

The Dt_Customer column was converted from text format into a proper datetime format.

### Text Cleaning

Categorical columns such as Education and Marital_Status were reviewed and cleaned for unnecessary whitespace.

### Data Validation

Numerical columns were checked for invalid negative values.

### Outlier Review

The Year_Birth column was reviewed for potential data-quality issues, including unusually early birth years.

## Final Result

The final cleaned dataset contains 2,240 rows and 29 columns with no missing values and no duplicate records.

The cleaned dataset is ready for further analysis and visualization.
