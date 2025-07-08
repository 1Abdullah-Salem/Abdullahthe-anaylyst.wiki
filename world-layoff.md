 Data Collection:
The original dataset was sourced from [Layoffs.fyi](https://layoffs.fyi/), a public tracker of tech layoffs, and imported into MySQL as a raw table named layoffs.

🛠️ Data Cleaning Process (SQL):
Remove Duplicates

Used a CTE with ROW_NUMBER() to identify exact duplicates based on multiple fields.

Deleted records where row_num > 1.

Trim Text Fields

Removed extra spaces from company names using TRIM().

Fix Inconsistent Categories

Standardized industry values (e.g., changed crypto% to crypto).

Correct Country Formatting

Removed trailing periods in country names using TRIM(TRAILING '.').

Handle Null Values

Deleted rows with both percentage_laid_off and total_laid_off missing.

Flagged and reviewed null or empty industries.

Dropped Unnecessary Columns

Removed row_num after the final cleaning step.

💻 Tools Used:
MySQL Workbench

SQL (CTEs, Window Functions, Update/Delete queries)

Raw dataset from Layoffs. fyi