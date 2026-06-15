# Customer Shopping Behavior Analytics Dashboard

## Overview

This project analyzes customer shopping behavior data and visualizes key business insights using **Python**, **Pandas**, **PostgreSQL**, and **Power BI**.

The objective is to understand customer purchasing patterns, spending behavior, product preferences, discounts, subscriptions, and purchase frequency to support data-driven business decisions.

---

## Dataset

The dataset contains **3,900 customer records** with information such as:

* Customer ID
* Age
* Gender
* Item Purchased
* Product Category
* Purchase Amount (USD)
* Location
* Size
* Color
* Season
* Review Rating
* Subscription Status
* Shipping Type
* Discount Applied
* Promo Code Used
* Previous Purchases
* Payment Method
* Frequency of Purchases

---

## Project Workflow

### 1. Data Collection

* Imported customer shopping behavior dataset using Pandas.
* Loaded data from CSV format.

### 2. Data Exploration

Performed:

* Data inspection using `info()`
* Statistical summary using `describe()`
* Missing value analysis
* Data quality checks

### 3. Data Cleaning

* Filled missing values in **Review Rating** using category-wise median values.
* Standardized column names by:

  * Converting to lowercase
  * Replacing spaces with underscores
* Renamed columns for consistency.
* Removed duplicate information from `promo_code_used`.

### 4. Feature Engineering

Created additional features:

#### Age Groups

Customers were segmented into:

* Young Adult
* Adult
* Middle-aged
* Senior

#### Purchase Frequency Days

Converted purchase frequencies into numerical values:

| Frequency | Days |
| --------- | ---- |
| Weekly    | 7    |
| Bi-Weekly | 14   |
| Monthly   | 30   |
| Quarterly | 90   |
| Annually  | 365  |

### 5. Database Integration

* Connected Python with PostgreSQL using SQLAlchemy.
* Created a dedicated database for customer behavior analytics.
* Prepared cleaned data for storage and reporting.

### 6. Dashboard Development

Developed an interactive Power BI dashboard to visualize:

* Total Sales
* Customer Distribution
* Category Performance
* Purchase Frequency Analysis
* Subscription Trends
* Seasonal Shopping Patterns
* Customer Ratings
* Discount Impact Analysis

---

## Technologies Used

### Programming

* Python

### Libraries

* Pandas
* SQLAlchemy
* Psycopg2

### Database

* PostgreSQL

### Visualization

* Power BI

---

## Key Insights

* Identified high-performing product categories.
* Analyzed customer spending habits.
* Examined the impact of discounts and promo codes.
* Studied seasonal purchasing trends.
* Evaluated customer satisfaction through review ratings.
* Segmented customers based on age groups and purchase frequency.

---

## Project Structure

```text
├── analytics.ipynb
├── customer_shopping_behavior.csv
├── customer_behaviour_dashboard.pbix
├── README.md
```

---

## How to Run

### Clone Repository

```bash
git clone https://github.com/your-username/customer-shopping-behavior-analytics.git
```

### Install Dependencies

```bash
pip install pandas sqlalchemy psycopg2-binary
```

### Run Notebook

```bash
jupyter notebook analytics.ipynb
```

### Open Dashboard

Open:

```text
customer_behaviour_dashboard.pbix
```

using Microsoft Power BI Desktop.

---

## Future Improvements

* Customer segmentation using machine learning.
* Sales forecasting models.
* Recommendation system implementation.
* Real-time dashboard integration.
* Customer Lifetime Value (CLV) analysis.

---

## Author

Arun Kumar Kakarla

Information Technology Student


---

## License

This project is intended for educational and learning purposes.
