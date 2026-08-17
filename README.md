                                                      Smart Agriculture Data Cleaning and Preprocessing


1. Dataset

This project uses a Smart Agriculture dataset containing crop and environmental parameters that can be used for agricultural monitoring and irrigation-related analysis.

The dataset contains information about:

Crop type
Soil type
Seedling growth stage
Moisture index (MOI)
Temperature
Humidity
Result


2. Dataset Source

The dataset was obtained from Kaggle:

Smart Agriculture Dataset


3. Original Dataset

The raw dataset contains:

Rows: 16,411
Columns: 7

The original columns are:

crop ID, soil_type, Seedling Stage, MOI, temp, humidity, result


4. Data Quality Problems Identified
Missing Values

Missing values were checked for all columns.

Result: No missing values were found.

Duplicate Records

Duplicate records were checked.

Duplicate records found: 128

These duplicate records were removed during preprocessing.

Outliers

Outliers were checked in the numerical parameters using the Interquartile Range (IQR) method.

The numerical parameters checked were:

MOI
Temperature
Humidity

Result: No outliers were detected.


5. Preprocessing Techniques

The following preprocessing techniques were applied:

5.1 Duplicate Removal

The 128 duplicate records were removed using the drop_duplicates() method.

5.2 Column Renaming

Column names were renamed for consistency and easier programming.

For example:

crop ID → crop_id
Seedling Stage → seedling_stage


5.3 Outlier Detection

The IQR method was used to detect possible outliers in numerical sensor parameters.

No outliers were detected, so no outlier removal was required.


5.4 Categorical Encoding

The categorical columns were:

Crop ID
Soil Type
Seedling Stage

One-hot encoding was applied to convert these categorical values into numerical 0/1 features.


5.5 Numerical Standardization

The following numerical sensor parameters were standardized using StandardScaler:

MOI
Temperature
Humidity

The result column was not standardized because it represents the outcome/target variable.


6. Final Dataset

After preprocessing:

Rows: 16,283
Columns: 24

The final cleaned dataset is stored as:

cropdata_cleaned.csv


7. Files in This Repository
Smart-Agriculture-Data-Preprocessing/
│
├── cropdata_updated.csv
├── cropdata_cleaned.csv
├── preprocess.py
└── README.md


8. Technologies Used
Python
Pandas
NumPy
Scikit-learn
Google Colab
GitHub


9. Objective

The objective of this preprocessing task is to prepare real-world smart agriculture data for further data analysis and machine-learning applications by improving data quality, removing duplicate records, encoding categorical variables, and standardizing numerical sensor parameters.