# Task 1 — Data Cleaning and Preprocessing

## 🔍 Key Findings

- Cleaned **2,240 records across 29 fields** to achieve **zero null values**.
- Imputed **24 missing Income values** using the dataset median of **₹51,381.50**; no zero values were present.
- Corrected **3 implausible Year_Birth records** (1893, 1899, 1900) using the median birth year.
- Confirmed **0 duplicate rows** across the dataset.
- Retained **8 high-income IQR outliers** deliberately — capping them would have removed genuine high-value customers from downstream segmentation.

## 🎯 Objective

Clean and preprocess a raw dataset by handling missing values, checking duplicates, correcting inconsistent formats and preparing the data for analysis.

## 📊 Dataset Used

- **Customer Personality Analysis Dataset**
- **2,240 records**
- **29 fields**

## 🛠️ Tools Used

- Microsoft Excel
- CSV Dataset Files

## 🔬 Work Performed

- Split raw data into proper columns using **Text to Columns**.
- Corrected **3 implausible values** in the `Year_Birth` column using the median birth year.
- Imputed **24 missing Income values** using the dataset median (**₹51,381.50**).
- Converted the `Dt_Customer` column into proper **Date format**.
- Checked for duplicate rows and verified dataset consistency (**0 duplicates found**).
- Performed **outlier analysis** using box-whisker plots.
- Produced a cleaned dataset with **zero missing values**, documented in a summary-of-changes log.

## 📁 Files Included

- Raw Dataset
- Cleaned Dataset
- Marketing Campaign Dataset
- Summary of Changes Document

## 📈 Outcome

Cleaned and standardised **2,240 records to zero nulls** while making a deliberate judgement call to retain high-income outliers, preserving high-value customer segments for future segmentation and analysis.
