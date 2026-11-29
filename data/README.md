
# Course Datasets

This folder contains the local datasets required by the Data Science & Generative AI course notebooks.

The actual datasets are excluded from GitHub using the root `.gitignore` file.

## Required datasets

| Filename | Used in | Purpose |
|---|---|---|
| fake_sales.xlsx | 2_04 | Sales data and aggregation |
| students.csv | 2_05 | Exploratory Data Analysis |
| credit_data_final.csv | 5_01 | Random Forest and GBDT |
| students_two.csv | 5_02 | Modelling Hackathon |
| EDA-DP.csv | 7_01 seminar (salary EDA) | Data science salaries, 16,534 records |
| loan_data.csv | 7_02 seminar (loan modelling) | Loan approvals, 50,000 records, all numeric |
| chest-xray-pneumonia/ | 7_01 CNN | CNN chest X-rays (downloaded by the notebook via the Kaggle CLI, ~2 GB) |

## Setup instructions

1. Obtain the datasets from the relevant Warwick course materials.
2. Extract the files if they are supplied in a ZIP archive.
3. Place the four individual files directly inside this folder.
4. Do not rename the files unless the corresponding notebook paths are also updated.

## Important

The datasets are kept locally and are not uploaded to the public GitHub repository.

The completed copies in `completed/` already read from this folder (`../../data/...`); the original root notebooks are unchanged and expect the files in their own directory.
