#  Customer Data & Purchases Analysis (Python / Pandas)

A comprehensive analytical solution using **Python** to explore customer data, clean and standardize records, and analyze spending patterns, age demographics, gender distribution, and customer ratings from the `customer_data.csv` dataset.

## 📌 Table of Contents
- [Overview](#-overview)
- [Data Structure & Quality](#-data-structure--quality)
- [Data Cleaning & Standardization](#-data-cleaning--standardization)
- [Exploratory Data Analysis (EDA)](#-exploratory-data-analysis--eda-)
- [Category & Gender Analysis](#-category--gender-analysis)
- [PurchaseAmount & Date Analysis](#-PurchaseAmount--Date-Analysis)
- [Key Metrics & Statistics](#-key-metrics--statistics)
- [Code & Implementation](#-code--implementation)

## 📖 Overview
This project enables data analysts and stakeholders to:
- Inspect raw data quality and detect missing values, duplicates, and anomalous/illogical entries.
- Clean and standardize text, numerical, and date fields to ensure analytical readiness.
- Track total purchase amounts (`PurchaseAmount`) and their distribution across product categories (`ProductCategory`) and gender (`Gender`).
- Analyze age distributions (`Age` / `AgeClean`) and customer ratings (`Rating`) through clear visualizations.
- 
<a id="-data-structure--quality"></a>
## 🏗️ Data Structure & Quality
The analysis is built on a raw customer dataset loaded from `customer_data.csv` with an initial shape of **2,150 rows × 11 columns**, refined after preprocessing to **2,100 rows × 10 columns**:

Data Components & Fields:
- `CustomerID`: Unique customer identifier (2,100 unique values after deduplication).
- `Name`: Customer name (48 unique values, no missing entries).
- `Age` & `AgeClean`: Original age before cleaning, and the cleaned age column after handling outliers and missing values.
- `Gender`: Customer gender after case normalization, mapping, and missing-value handling.
- `Email`: Customer email address (144 unique values, no missing entries).
- `PurchaseAmount`: Purchase transaction value.
- `PurchaseDate`: Date of purchase converted into `datetime` format.
- `ProductCategory`: Purchased product category (`Books`, `Toys`, `Clothing`, `Home`, `Electronics`, and `Unknown` for missing values).
- `Rating`: Customer rating (on a scale from 1 to 5).
- Dropped Columns: The completely empty `Unnamed` column and a duplicate gender column at the end of the table.

<a id="-data-cleaning--standardization"></a>
## 🖥️ Data Cleaning & Standardization
A structured workflow in Jupyter Notebook to transform raw records into reliable analytical data:

Key Processing Stages:
1. **Initial Exploration (`Explore the data`)**: Inspected `head()`, `tail()`, `info()`, `nunique()`, `sample()`, and checked for duplicate and empty rows.
2. **Deduplication & Column Cleanup**: Removed **50 duplicate rows** via `drop_duplicates()`, dropped the `Unnamed` column and the trailing duplicate column, and stripped leading/trailing whitespace from column names.
3. **Age Cleaning (`Age` -> `AgeClean`)**: Retained ages within the valid range of **15 to 95**, converted out-of-range values (such as `-1.0` and `200.0`) to `NaN`, created the `AgeClean` column, and imputed missing values using the median (**55.0**).
4. **Standardizing Gender, Dates, Categories & Ratings**: Converted `Gender` to lowercase, standardized `m` and `f` to `male` and `female`, and filled missing values with `Unknown`; parsed `PurchaseDate` using `pd.to_datetime(..., dayfirst=True, errors='coerce')`; imputed missing `ProductCategory` values with `Unknown`; and filled missing `PurchaseAmount` and `Rating` entries with their respective medians.

<a id="-exploratory-data-analysis--eda-"></a>
## 📈 Exploratory Data Analysis (EDA)
Visual outputs consolidate the primary indicators into clear, readable charts:

Key Visualizations:
- **Total Purchase Amount by Product Category**: A horizontal bar chart sorting product categories in ascending order by total `PurchaseAmount`, highlighting the `Unknown` category in gray (`#9AA0A6`) versus known categories in green (`#48B187`), with exact numerical labels displayed beside each bar.
- **Customer Distribution by Gender**: A pie chart illustrating percentage shares across `male`, `female`, and `Unknown` using custom colors (`#48B187`, `#EB7CC0`, `#B0B0B0`).
- **Total Spending by Gender**: Aggregated `PurchaseAmount` per gender via `groupby('Gender')['PurchaseAmount'].sum()`, recording **470,983.90** for `male`, **464,833.72** for `female`, and **135,890.57** for `Unknown`.
- **Age Distribution by Gender**: A comparative distribution plot examining age patterns across gender groups.

## 👤 Category & Gender Analysis
The analysis provides insights into customer base composition and purchasing behavior across segments:

Key Findings:
- **Record Counts by Gender**: Post-cleaning, the dataset comprises **942** records for `male`, **891** for `female`, and **267** for `Unknown` (totaling **2,100** records).
- **Product Categories**: Identified categories include `Books`, `Toys`, `Clothing`, `Home`, and `Electronics`, alongside `Unknown` for unspecified records.
- **Customer Ratings**: After median imputation, `Rating` values range between **1.0** and **5.0**.
  
  ![Sum purchase by category](https://github.com/RawanAlali/Customer-Purchases-Data-Analysis/blob/main/Images/Chart-1-01.jpg?raw=true)


## 📅 PurchaseAmount & Date Analysis
This section examines purchasing behavior (`PurchaseAmount`) over time by aggregating total sales across the **day of the month (`Day`)** and the **month of the year (`Month`)**, helping identify high-activity periods and seasonal dips.

#### 1. Total Purchase Amount by Day (`Sum purchase by day`)
![Sum purchase by day](https://github.com/RawanAlali/Customer-Purchases-Data-Analysis/blob/main/Images/Chart-1-05.jpg?raw=true)

This line chart tracks cumulative purchase amounts across days **1 through 31** of the month, showing noticeable fluctuations throughout the monthly cycle:
* **Daily Peaks:** Spending surges early and mid-month, peaking around **Day 6** (exceeding **39,000**), followed by strong spikes on **Day 8** (**38,300**), **Day 17** (**38,500**).
* **Daily Lows:** Totals drop noticeably around **Day 15** (**25,800**),  reaching the lowest point on **Day 31** (**21,800**)—which is partly explained by the fact that not all months include a 31st day.

#### 2. Total Purchase Amount by Month (`Sum purchase by Month`)
![Sum purchase by Month](https://github.com/RawanAlali/Customer-Purchases-Data-Analysis/blob/main/Images/Chart-1-06.jpg?raw=true)

This bar chart illustrates total purchase amounts from **Month 1 to Month 12**, revealing a distinct seasonal trend across the year:
* **Highest-Performing Months:** **December (Month 12)** and **May (Month 5)** lead total spending (each surpassing **100,000**), closely followed by **June (Month 6)** (**100,000**), **November (Month 11)** (**98,800**).
* **Mid-to-Late Summer Dip:** Total purchases decline steadily starting in **July (Month 7)** (**74,800**) down to an annual low in **September (Month 9)** (**59,500**), before rebounding in **October (Month 10)** (**73,000**) and surging in Q4.

## 📦 Key Metrics & Statistics
Summary statistics for `PurchaseAmount` after preprocessing across **2,100** records:

- **Mean**: `510.34` (`510.337233`)
- **Standard Deviation (`std`)**: `281.76` (`281.756161`)
- **Minimum (`min`)**: `5.06`
- **Median / 50th Percentile (`50%`)**: `519.42`
- **25th Percentile (`25%`)**: `275.41` | **75th Percentile (`75%`)**: `748.61` (`748.605000`)
- **Maximum (`max`)**: `999.56`

## 🧮 Code & Implementation
All loading, cleaning, and analytical steps are implemented in Python notebook cells using `pandas`, `numpy`, `matplotlib`, and `seaborn`:

```python
# Load and deduplicate dataset
df = pd.read_csv(r'C:\Users\HP\Downloads\customer_data.csv')
df.drop_duplicates(inplace=True)
df = df.drop(columns=['Unnamed', df.columns[-1]])
df.columns = df.columns.str.strip()

# Clean Age, Gender, PurchaseAmount, PurchaseDate, ProductCategory, and Rating
df['Age'] = df['Age'].where((df['Age'] >= 15) & (df['Age'] <= 95), np.nan)
df.insert(3, 'AgeClean', df['Age'])
df['AgeClean'] = (df['AgeClean'].fillna(df['AgeClean'].median())).round(1)

df['Gender'] = df['Gender'].str.lower().fillna('Unknown').replace({'m': 'male', 'f': 'female'})
df['PurchaseAmount'] = df['PurchaseAmount'].fillna(df['PurchaseAmount'].median())
df['PurchaseDate'] = pd.to_datetime(df['PurchaseDate'], dayfirst=True, errors='coerce')
df['ProductCategory'] = df['ProductCategory'].fillna('Unknown')
df['Rating'] = df['Rating'].fillna(df['Rating'].median())
```
