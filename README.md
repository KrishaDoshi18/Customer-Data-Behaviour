
# Customer Data Behaviour

A small analysis project exploring customer shopping behaviour using a provided CSV dataset. The repository includes an analysis notebook, example SQL queries, and required Python packages to reproduce the results.

## Repository contents

- `customer_shopping_behavior.csv` — raw dataset (transactions, customer attributes, product info).
- `Customer_Data_Analysis.ipynb` — exploratory data analysis, visualisations, and notes.
- `Customer_Data_Query.sql` — example SQL queries for slicing the dataset.
- `requirements.txt` — Python dependencies used in the notebook.

## Setup

1. Create a virtual environment (recommended):

```bash
python -m venv .venv
.
```

2. Activate the environment and install dependencies:

```bash
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

4. Launch the notebook:

```bash
jupyter notebook Customer_Data_Analysis.ipynb
```

## Usage

- Open `Customer_Data_Analysis.ipynb` and run the analysis cells.
- Use `customer_shopping_behavior.csv` to inspect the raw dataset.
- Use `Customer_Data_Query.sql` with any SQL engine by loading the dataset into a table named `customer`.

## Dataset overview

The dataset includes customer demographics, purchase details, shipping, review ratings, subscription status, and discount usage.

Key columns:

- `Customer ID` — unique identifier for each customer record.
- `Age`, `Gender`, `Location` — demographics.
- `Item Purchased`, `Category`, `Size`, `Color`, `Season` — product details.
- `Purchase Amount (USD)` — transaction revenue.
- `Shipping Type`, `Discount Applied`, `Promo Code Used`, `Subscription Status` — order behavior.
- `Review Rating` — customer satisfaction score.
- `Previous Purchases` — repeat buyer history.
- `Payment Method`, `Frequency of Purchases` — payment and shopping frequency.

## SQL queries

`Customer_Data_Query.sql` includes example questions such as:

- revenue by gender
- discount usage and spend behavior
- top products by review rating
- shipping type revenue comparison
- subscription status spend analysis
- customer loyalty segmentation
- product popularity by category


## Author 

Krisha 