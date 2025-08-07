
```sql
-- 📊 DATA CLEANING PROJECT -- LAYOFFS DATA

-- Step 0️⃣: View the original data

-- 🧹 STEP 1: REMOVE DUPLICATES
-- 🎯 Goal: Eliminate any repeated records


-- 🔄 STEP 2: STANDARDIZE THE DATA
-- 🎯 Goal: Ensure consistent formats (e.g., lowercase names, trimming spaces)

-- 🧪 STEP 3: HANDLE NULL OR BLANK VALUES
-- 🎯 Goal: Detect and manage missing data


-- Example: Replace blank value with NULLs in industry
using self join


-- 🧯 STEP 4: REMOVE UNNECESSARY COLUMNS/ROWS
-- 🎯 Goal: Keep only relevant data for analysis

-- Example: Drop column if exists (e.g., row_num) using drop query

-- Or: Delete rows with insufficient data where total _laid_off and percentage_laid_off are null 

-- Exploratory data analysis
top campanies whith most layoff
layoffs by industry,location,year
roling totals over time  using window functions



# SQL-Layoffs-Data-Cleaning-EDA
