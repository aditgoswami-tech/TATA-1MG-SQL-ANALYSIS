# TATA 1mg | SQL Data Analysis Project

**Author:** ADIT GOSWAMI  
**Database:** `TATA1MG_DB`  
**SQL Platform:** MySQL / MySQL Workbench

## Project overview
This project uses SQL to explore order performance, city-level demand, express delivery timelines, Fever & Cold category sales growth, and product substitutions. It is designed as a portfolio project demonstrating practical SQL analysis on a retail-pharmacy style dataset.

## Business questions
1. What are the total orders, delivered orders, delivered revenue, and average order value (AOV)?
2. Which 10 cities contribute the most orders?
3. Which cities have the highest percentage of express orders taking more than 60 minutes?
4. How did Fever & Cold sales change by region between September–October 2025 and September–October 2026?
5. Which product categories have the highest estimated customer savings from substitutions?

## Key findings from the supplied MySQL Workbench outputs

### 1. Order performance
- The visible AOV result is **1,162.806459**.
- The screenshot does not show the result grids for total orders, delivered orders, or delivered revenue. Those values are intentionally not reported.

### 2. Top cities by order count
- Delhi leads with **5,022 orders (16.74%)**.
- Bengaluru follows with **4,501 orders (15.00%)**.
- Mumbai ranks third with **3,929 orders (13.10%)**.
- The top 3 cities account for **44.84%** of all orders, based on the displayed percentages.

### 3. Express delivery performance
- Pune has the highest late express-order percentage at **28.22%** across **723** orders with a non-null delivery duration.
- The next highest percentages are Delhi (**8.13%**) and Gurugram (**8.05%**).
- Pune is a clear area for further delivery-performance investigation.

### 4. Fever & Cold sales growth
- North records the highest displayed year-over-year growth at **92.44%**.
- Central grows by **62.85%**, West by **49.05%**, South by **29.14%**, and East by **23.14%**.
- All five regions show positive growth in the query output.

### 5. Product substitutions
- Diabetes has the highest displayed customer-savings total: **275,291.91**.
- Fever & Cold has the largest item volume (**9,343**) among the five categories, but the lowest switched percentage (**14.87%**).
- Cardiac has the highest switched percentage (**18.63%**) among the five categories shown.

## Repository structure
```text
TATA-1MG-SQL-ANALYSIS/
├── README.md
├── TATA1MG_SQL_QUERIES.sql
├── PROJECT_OVERVIEW.md
├── BUSINESS_QUESTIONS.md
├── DATABASE_SCHEMA.md
├── SQL_CONCEPTS.md
├── KEY_INSIGHTS.md
├── BUSINESS_RECOMMENDATIONS.md
├── PROJECT_REPORT.md
├── results/
│   ├── Q1_BUSINESS_METRICS.csv
│   ├── Q2_TOP_10_CITIES.csv
│   ├── Q3_EXPRESS_DELIVERY.csv
│   ├── Q4_FEVER_COLD_GROWTH.csv
│   └── Q5_PRODUCT_SUBSTITUTION.csv
└── screenshots/
    ├── Q1_BUSINESS_METRICS.webp
    ├── Q2_TOP_CITIES.webp
    ├── Q3_EXPRESS_DELIVERY.webp
    ├── Q4_FEVER_COLD_GROWTH.webp
    └── Q5_PRODUCT_SUBSTITUTION.webp
```

## How to run
1. Open MySQL Workbench and connect to your MySQL server.
2. Load the database and confirm that `TATA1MG_DB` exists.
3. Open `TATA1MG_SQL_QUERIES.sql`.
4. Execute the questions one at a time.
5. Compare the result grids with the screenshots and CSV files in `results/`.

## Important analysis notes
- The AOV query in the SQL file divides the sum of `ORDER_VALUE` across all orders by the count of all orders. It is not restricted to delivered orders.
- The express-delivery percentage uses a threshold of **more than 60 minutes**. `COUNT(MINUTES_TAKEN)` excludes rows where the delivery duration is `NULL`.
- The Fever & Cold date filters use an inclusive upper bound of October 31. If `ORDER_DATETIME` contains times, this may omit records later on October 31. Consider an exclusive upper bound of November 1 when refining the analysis.
- The substitution savings calculation depends on `SELLING_PRICE` representing the original product's baseline price and `OI.UNIT_PRICE` representing the amount charged. Confirm those meanings in the source data before treating the value as realized savings.
- The screenshots are the evidence for reported output values. No missing metrics have been estimated.

## Author
**ADIT GOSWAMI**
