# Day 11 — Company Employee Data Cleaning

A beginner-friendly Pandas data-cleaning assignment based on a messy company employee dataset. The project identifies missing values, inconsistent entries, incorrect data types, and duplicate records, then applies suitable cleaning techniques and verifies the final dataset.

## Project Files

```text
Day11/
│
├── day_11_practise.ipynb
├── Day11_Messy_Company_Employee_Dataset.csv
├── Day11_Cleaned_Company_Employee.ipynb
├── Day11_Cleaned_Company_Employee_Dataset.csv
└── README.md
```

## Files Description

### `day_11_practise.ipynb`
Practice notebook containing the Day 11 Pandas data-cleaning concepts and examples.

### `Day11_Messy_Company_Employee_Dataset.csv`
Original employee dataset containing intentional data-quality problems such as missing values, inconsistent entries, incorrect data types, and duplicate records.

### `Day11_Cleaned_Company_Employee.ipynb`
Main assignment notebook containing the complete data-cleaning workflow.

### `Day11_Cleaned_Company_Employee_Dataset.csv`
Final dataset exported after applying the cleaning process.

### `README.md`
Project documentation describing the dataset, cleaning process, and files included in the folder.

## Cleaning Tasks

The assignment covers:

1. Loading the CSV using Pandas
2. Inspecting the dataset using `head()`, `shape`, `info()`, and `describe()`
3. Identifying and quantifying missing values using `isnull()`
4. Calculating missing-value percentages
5. Detecting incorrect numerical data types
6. Converting numerical columns using `pd.to_numeric()`
7. Converting `Joining_Date` to a datetime type
8. Handling numerical missing values using median imputation
9. Handling categorical missing values using mode imputation
10. Demonstrating forward filling with `ffill()`
11. Detecting inconsistent categorical values
12. Removing unnecessary spaces with `str.strip()`
13. Standardizing capitalization with `str.title()`
14. Detecting duplicate records using `duplicated()`
15. Removing duplicates using `drop_duplicates()`
16. Comparing the dataset before and after cleaning
17. Exporting the final cleaned dataset using `to_csv()`
18. Verifying the exported CSV

## Technologies Used

- Python
- Pandas
- Jupyter Notebook
- CSV

## Key Pandas Functions

```python
pd.read_csv()
df.head()
df.info()
df.describe()
df.isnull()
df.isnull().sum()
df.fillna()
df.dropna()
df.duplicated()
df.drop_duplicates()
pd.to_numeric()
pd.to_datetime()
df.ffill()
df.to_csv()
```

## Cleaning Decisions

Different techniques are selected according to the type and meaning of the data.

- **Numerical missing values:** median imputation
- **Categorical missing values:** mode imputation
- **Invalid numerical values:** converted to `NaN` using `errors="coerce"`
- **Date values:** converted using `pd.to_datetime()`
- **Extra whitespace:** removed using `str.strip()`
- **Inconsistent capitalization:** standardized using `str.title()`
- **Exact duplicate records:** removed using `drop_duplicates()`
- **Forward filling:** demonstrated separately, but not used for independent employee attributes such as salary or age

`dropna()` is not used as the primary solution because removing employee records unnecessarily would result in loss of information when suitable imputation methods are available.

## Expected Outcome

The final dataset should:

- Have consistent data types
- Contain standardized categorical values
- Have missing values handled appropriately
- Contain no exact duplicate records
- Be suitable for further analysis
- Be available as a cleaned CSV file

## Learning Outcome

This project demonstrates a complete beginner-level data-cleaning workflow using Pandas and shows how data-quality problems can be identified, quantified, corrected, and verified before performing further analysis.
