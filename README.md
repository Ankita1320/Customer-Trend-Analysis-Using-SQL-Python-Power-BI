# Customer Shopping Behavior Analysis

## Project Overview

This project focuses on analyzing customer shopping behavior using
Python, Pandas, and SQL databases. It demonstrates a data preparation
and database integration workflow in which raw customer shopping data is
cleaned, transformed, and prepared for storage in a relational database.

The project is implemented in a Jupyter Notebook and includes connection
examples for PostgreSQL, MySQL, and Microsoft SQL Server.

## Objectives

-   Load customer shopping data from a CSV file.
-   Explore the dataset and inspect its structure and summary
    statistics.
-   Identify and handle missing values.
-   Standardize column names for easier analysis and database use.
-   Create customer age groups.
-   Convert purchase frequency categories into approximate day
    intervals.
-   Remove a redundant column after checking its relationship with
    another field.
-   Load the processed dataset into a SQL database.

## Technologies Used

-   **Python** -- Data processing and scripting
-   **Jupyter Notebook** -- Interactive development environment
-   **Pandas** -- Data loading, cleaning, transformation, and
    exploration
-   **SQLAlchemy** -- SQL database connectivity
-   **PostgreSQL** -- Relational database option
-   **MySQL** -- Relational database option
-   **Microsoft SQL Server** -- Relational database option
-   **psycopg2-binary** -- PostgreSQL driver
-   **PyMySQL** -- MySQL driver
-   **pyodbc** -- SQL Server connectivity
-   **ODBC Driver 17 for SQL Server** -- Required SQL Server driver in
    the notebook configuration

## Project Structure

``` text
Customer-Shopping-Behavior-Analysis/
│
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_shopping_behavior.csv
└── README.md
```

The CSV file is the input dataset and should be placed in the same
directory as the notebook, unless the file path in the notebook is
updated.

## Workflow

### 1. Data Loading

The dataset is loaded into a Pandas DataFrame:

``` python
import pandas as pd

df = pd.read_csv("customer_shopping_behavior.csv")
```

The notebook then previews the data, checks its structure using
`df.info()`, and generates descriptive statistics using
`df.describe(include="all")`.

### 2. Missing Value Handling

The notebook checks missing values with:

``` python
df.isnull().sum()
```

Missing values in the `Review Rating` column are filled using the median
review rating within the corresponding product category:

``` python
df["Review Rating"] = df.groupby("Category")["Review Rating"].transform(
    lambda x: x.fillna(x.median())
)
```

This uses category-level medians rather than one overall median.

### 3. Column Name Standardization

Column names are converted to lowercase and spaces are replaced with
underscores. The purchase amount column is also renamed:

``` python
df.columns = df.columns.str.lower()
df.columns = df.columns.str.replace(" ", "_")
df = df.rename(columns={"purchase_amount_(usd)": "purchase_amount"})
```

This makes column names easier to reference in Python and SQL.

### 4. Customer Age Group Creation

A new `age_group` column is created by dividing customer ages into four
quantile-based groups:

``` python
labels = ["Young Adult", "Adult", "Middle-aged", "Senior"]
df["age_group"] = pd.qcut(df["age"], q=4, labels=labels)
```

The labels represent the four age groups used in the notebook. Since
`qcut` creates quantile-based groups, the actual age boundaries depend
on the dataset.

### 5. Purchase Frequency Transformation

The categorical purchase frequency values are mapped to approximate
numbers of days in a new column named `purchase_frequency_days`.

  Purchase Frequency     Days
  -------------------- ------
  Weekly                    7
  Fortnightly              14
  Bi-Weekly                14
  Monthly                  30
  Quarterly                90
  Every 3 Months           90
  Annually                365

The mapping is implemented as:

``` python
frequency_mapping = {
    "Fortnightly": 14,
    "Weekly": 7,
    "Monthly": 30,
    "Quarterly": 90,
    "Bi-Weekly": 14,
    "Annually": 365,
    "Every 3 Months": 90
}

df["purchase_frequency_days"] = df["frequency_of_purchases"].map(
    frequency_mapping
)
```

### 6. Redundant Column Removal

The notebook compares `discount_applied` and `promo_code_used` and
checks whether their values match:

``` python
(df["discount_applied"] == df["promo_code_used"]).all()
```

It then removes `promo_code_used`:

``` python
df = df.drop("promo_code_used", axis=1)
```

This removal follows the notebook's equality check. If the dataset
changes, verify that the two columns are still equivalent before
dropping either one.

### 7. Database Integration

The processed DataFrame is written to a SQL database using SQLAlchemy.
The notebook provides three alternative configurations.

#### Option A: PostgreSQL

Install the dependencies:

``` bash
pip install psycopg2-binary sqlalchemy
```

Configure the connection:

``` python
from sqlalchemy import create_engine

username = "postgres"
password = "YOUR_POSTGRES_PASSWORD"
host = "localhost"
port = "5432"
database = "customer_behavior"

engine = create_engine(
    f"postgresql+psycopg2://{username}:{password}@{host}:{port}/{database}"
)

df.to_sql("customer", engine, if_exists="replace", index=False)
```

#### Option B: MySQL

Install the dependencies:

``` bash
pip install pymysql sqlalchemy
```

Configure the connection:

``` python
from sqlalchemy import create_engine

username = "root"
password = "YOUR_MYSQL_PASSWORD"
host = "localhost"
port = "3306"
database = "customer_behavior"

engine = create_engine(
    f"mysql+pymysql://{username}:{password}@{host}:{port}/{database}"
)

df.to_sql("customer", engine, if_exists="replace", index=False)
```

The notebook also reads back a sample:

``` python
pd.read_sql("SELECT * FROM customer LIMIT 5;", engine)
```

#### Option C: Microsoft SQL Server

Install the Python dependencies:

``` bash
pip install pyodbc sqlalchemy
```

You must also install a compatible Microsoft SQL Server ODBC driver
separately. The notebook uses ODBC Driver 17 for SQL Server.

Configure the connection:

``` python
from sqlalchemy import create_engine
from urllib.parse import quote_plus

username = "sa"
password = "YOUR_SQL_SERVER_PASSWORD"
host = "localhost"
port = "1433"
database = "customer_behavior"

driver = quote_plus("ODBC Driver 17 for SQL Server")

engine = create_engine(
    f"mssql+pyodbc://{username}:{password}@{host},{port}/{database}?driver={driver}"
)

df.to_sql("customer", engine, if_exists="replace", index=False)
```

The notebook reads back a sample using SQL Server syntax:

``` python
pd.read_sql("SELECT TOP 5 * FROM customer;", engine)
```

**Note:** PostgreSQL, MySQL, and SQL Server are alternative database
configurations. You only need to configure and run the section for the
database you intend to use.

## Installation and Setup

### Prerequisites

-   Python 3.x
-   Jupyter Notebook or JupyterLab
-   The customer shopping behavior CSV dataset
-   A SQL database installation if you want to run database integration

### 1. Clone the repository

``` bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Customer-Shopping-Behavior-Analysis
```

### 2. Install the required packages

For data processing:

``` bash
pip install pandas jupyter
```

Install the driver and SQLAlchemy packages for the database you plan to
use:

``` bash
# PostgreSQL
pip install psycopg2-binary sqlalchemy

# MySQL
pip install pymysql sqlalchemy

# Microsoft SQL Server
pip install pyodbc sqlalchemy
```

### 3. Add the dataset

Place `customer_shopping_behavior.csv` in the project directory,
alongside the notebook.

### 4. Launch Jupyter Notebook

``` bash
jupyter notebook
```

Open `Customer_Shopping_Behavior_Analysis.ipynb` and run the cells in
order.

### 5. Configure database credentials

Before running a database integration section:

1.  Create the `customer_behavior` database in your selected database
    system.
2.  Update the username, password, host, port, and database settings.
3.  Ensure the relevant database server and driver are installed and
    running.
4.  Execute the corresponding database section.

## Output

After successful execution, the cleaned and transformed customer dataset
is available in the Pandas DataFrame `df`.

The database integration sections write this DataFrame to a table named
`customer` in the selected database.

The notebook uses `if_exists="replace"`, which replaces an existing
table with the same name. Be careful when rerunning this operation if
the table contains data you need to preserve.

## Security Notes

-   Do not commit database passwords, API keys, or other credentials to
    GitHub.
-   Use environment variables or a local `.env` file (excluded from
    version control) for database credentials.
-   If a real database password has previously been committed or shared,
    rotate it.
-   Add `.env` and other files containing secrets to `.gitignore`.

## Future Improvements

Possible extensions to this project include:

-   Exploratory data analysis with visualizations.
-   Customer segmentation based on shopping patterns.
-   Analysis of product category and purchase behavior.
-   Analysis of discount usage and customer spending.
-   SQL queries for customer and product insights.
-   An interactive dashboard using Power BI, Tableau, or Streamlit.

These are potential extensions and are not claimed as completed notebook
features.

## Author

**Your Name**

Update this section with your name, GitHub profile, and project links.

## License

Add a license to the repository if you intend to distribute or reuse the
project publicly.
#   C u s t o m e r - T r e n d - A n a l y s i s - U s i n g - S Q L - P y t h o n - P o w e r - B I  
 