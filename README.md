This project involves cleaning a raw dataset of car prices using Python (Pandas). The dataset had missing values, duplicates, inconsistent text formats, and incorrect data types which were handled systematically.

Tools Used
- Python (Pandas)
- Google Colab / Jupyter Notebook
- GitHub

Files in this Repository
- car_prices_cleaning.ipynb – Jupyter Notebook with full cleaning code
- car_prices_cleaned.csv – Final cleaned dataset
- README.md – Project overview and instructions

Cleaning Steps Applied
- Removed duplicate rows
- Handled missing values:
  - Essential rows dropped
  - Others filled with median or placeholders
- Standardized text fields (like make, transmission, color)
- Converted `saledate` to datetime format
- Renamed column headers to be lowercase with underscores
- Fixed data types for numeric and date columns