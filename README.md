# SQL Data Cleaning and EDA

This project contains MySQL scripts for cleaning a layoffs dataset and performing exploratory data analysis (EDA). The SQL uses staging tables so the original `layoffs` table is preserved.

## Files

| File | Description |
| --- | --- |
| `Data Cleaning.sql` | Removes duplicate and unnecessary data, standardizes values, fills supported missing values, and converts the date column to `DATE`. |
| `Data Cleaning Over Company_Laid_Offs.sql` | Repeat cleaning workflow based on the company layoffs dataset. |
| `EDA(Exploratory-Data-Analysis) Over Company_Laid_Offs.sql` | Explores layoff totals by company, industry, location, year, and month, including rolling totals and yearly rankings. |

## Requirements

- MySQL 8.0 or later
- A database containing a source table named `layoffs`
- A MySQL client such as MySQL Workbench or the MySQL CLI

The scripts use MySQL features including window functions, common table expressions (CTEs), `STR_TO_DATE`, and `YEAR`.

## Usage

1. Create or select the database that contains the `layoffs` table.
2. Run `Data Cleaning.sql` to create and populate `layoffs_staging`, then `layoffs_staging2`.
3. Run `EDA(Exploratory-Data-Analysis) Over Company_Laid_Offs.sql` against the cleaned `layoffs_staging2` table.

Example using the MySQL CLI:

```powershell
mysql -u <username> -p <database_name> < "Data Cleaning.sql"
mysql -u <username> -p <database_name> < "EDA(Exploratory-Data-Analysis) Over Company_Laid_Offs.sql"
```

## Expected Source Columns

The cleaning scripts expect these columns on the source `layoffs` table:

- `company`
- `location`
- `industry`
- `total_laid_off`
- `percentage_laid_off`
- `date`
- `stage`
- `country`
- `funds_raised_millions`
