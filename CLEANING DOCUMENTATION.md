# 🛠️ Data Cleaning & Preparation Documentation — Project 1

## 📋 Raw Dataset Overview
* **Initial Row Count:** 651 rows
* **Column Count:** 21 columns
* **Initial Data Quality Note:** 11 negative values were identified in the `Profit` column.

---

## 🧹 Data Cleaning & Preprocessing Steps

The following steps were executed sequentially to standardize and clean the dataset prior to analysis:

### 1. Text Standardization
* **Whitespace Removal (`TRIM`):** Applied `TRIM` across the entire table to remove all leading, trailing, and extra spaces.
* **Case Formatting (`PROPER`):** Cleaned text strings and capitalized the first letter of every word across all columns.

### 2. Data Type Formatting
* Verified and updated the **Data Type** of every column (dates, currencies, integers, percentages, and text) to ensure accurate calculations and pivot table aggregations.

### 3. Handling Missing & Invalid Values
* **Imputed Missing `Region` (Row 207):**
  * **Issue:** Missing value in the `Region` column.
  * **Resolution:** Populated using the corresponding `State` value (`Ohio` mapped to `Central`).
* **Dropped Missing `Sales` Record (Row 512):**
  * **Issue:** Missing value in the `Sales` column.
  * **Resolution:** Removed the entire row from the dataset to prevent distortion in revenue metrics.
* **Dropped Zero-Quantity Record (Row 557):**
  * **Issue:** `Quantity` value equaled `0`.
  * **Resolution:** Removed the entire row as an invalid order entry.

### 4. Duplicate Removal
* **Removed Duplicate Entry (Row 652):**
  * **Issue:** Row `652` was an exact duplicate of Row `122` (`Order-ID: ORD-00121`) with identical values across all columns.
  * **Resolution:** Deleted the duplicate record to maintain data integrity.