# Data Cleaning Project: Netflix Movies & TV Shows Dataset

## 📌 Project Overview
Data cleaning is the most critical step in data analysis. Real-world datasets are often incomplete, dirty, misaligned, or formatted incorrectly. 

This project demonstrates a systematic, professional approach to data cleaning using **Python** and **Pandas** on the **Kaggle Netflix Movies and TV Shows Dataset** (8,800+ rows).

---

## 📊 Dataset Summary
* **Source:** Kaggle (Netflix Movies & TV Shows)
* **Initial Shape:** 8,807 Rows x 12 Columns
* **Final Shape:** 8,797 Rows x 12 Columns
* **Original File:** `netflix_titles.csv`
* **Cleaned Output File:** `netflix_titles_cleaned.csv`
* **Jupyter Notebook:** `Data_Cleaning.ipynb`

---

## 🔍 Before vs After Statistics

| Metric / Column | Before Cleaning | After Cleaning | Action Taken & **WHY** |
| :--- | :--- | :--- | :--- |
| **Total Rows** | 8,807 rows | **8,797 rows** | Dropped 10 rows missing `date_added` (<0.11% of dataset) to enable clean `datetime` parsing. |
| **Duplicates** | 0 exact duplicates | **0 duplicates** | Verified row uniqueness to avoid skewed analytical metrics. |
| **`director` Nulls** | 2,634 missing | **0 missing** (Filled with `'Unknown'`) | **WHY:** Dropping 2,634 rows (~30% of data) causes massive data loss. Imputing `'Unknown'` preserves titles and release years. |
| **`cast` Nulls** | 825 missing | **0 missing** (Filled with `'Unknown'`) | **WHY:** Cast lists are missing in many documentaries/news shows; filling preserves row integrity. |
| **`country` Nulls** | 831 missing | **0 missing** (Filled with `'Unknown'`) | **WHY:** Prevents dropping 800+ records while leaving location analysis intact. |
| **`duration` Nulls** | 3 missing | **0 missing** (Fixed Misaligned Data) | **WHY:** Fixed data entry error where duration text (e.g. `74 min`, `84 min`) shifted into the `rating` column. |
| **`rating` Nulls** | 4 missing | **0 missing** (Filled with Mode `'TV-MA'`) | **WHY:** Preserves records by imputing the most common rating category. |
| **`date_added` Type** | `object` (string) | **`datetime64[ns]`** | Converted strings (`"September 25, 2021"`) to Pandas `datetime` objects for time-series analysis. |
| **`type`, `rating` Types**| `object` (string) | **`category`** | Converted to categorical data types for memory optimization. |

---

## 🛠️ Data Cleaning Pipeline (Step-by-Step)

### Step 1: Data Exploration & Null Audit
Loaded `netflix_titles.csv` and audited shape, missing value counts per column, and data types.

### Step 2: Deduplication Check
Checked for exact row duplicates and `(title, type)` duplicates to guarantee data uniqueness.

### Step 3: Fixing Data Misalignment
Detected 3 entries (e.g., Louis C.K. stand-up specials) where duration values were misaligned into the `rating` column. Extracted duration strings back into `duration` and reset `rating` to `'Unknown'`.

### Step 4: Missing Value Imputation (Never Delete Rows Blindly)
* **Text Metadata (`director`, `cast`, `country`):** Filled with `'Unknown'` rather than dropping thousands of rows.
* **Ratings (`rating`):** Imputed missing values with mode (`'TV-MA'`).
* **Date Added (`date_added`):** Dropped 10 rows lacking dates to ensure strict date conversion.

### Step 5: Data Type Standardization
* Stripped trailing/leading whitespace from text columns.
* Parsed `date_added` as Pandas `datetime64[ns]`.
* Converted `type` and `rating` to `category` dtypes.

### Step 6: Export
Exported clean dataframe to `netflix_titles_cleaned.csv`.

---

## 📁 Repository Structure
```text
├── Data_Cleaning.ipynb         # Main Jupyter Notebook with code, markdown & executed output stats
├── netflix_titles.csv          # Raw input dataset (Kaggle)
├── netflix_titles_cleaned.csv  # Cleaned output dataset
└── README.md                   # Project documentation & summary report
```

---

## 🚀 How to Run

### Option 1: Jupyter Notebook / VS Code
Open `Data_Cleaning.ipynb` in VS Code or Jupyter Lab and run all cells sequentially.

### Option 2: Command Line
```bash
jupyter notebook Data_Cleaning.ipynb
```
