# SQL Data Analysis Report — TATA 1mg

**Prepared by:** ADIT GOSWAMI  
**Database:** `TATA1MG_DB`  
**Platform:** MySQL Workbench

## 1. Executive Summary
This project analyzes five business areas using SQL. The supplied outputs show Delhi as the leading city by order volume, Pune as the city with the highest late express-order percentage, North as the fastest-growing region for Fever & Cold sales in the compared periods, and Diabetes as the category with the highest displayed customer-savings total.

The visible AOV is 1,162.806459. The screenshot does not show the other three Q1 metric outputs, so they are excluded from this report.

## 2. Method
The SQL script uses joins across order, customer, city, item, and product tables. Aggregations calculate counts, revenue, percentages, and category/region totals. CTEs structure the delivery-time and regional sales analyses.

## 3. Results

### 3.1 Order performance
- Average order value (visible output): **1,162.806459**.
- Total orders, delivered orders, and delivered revenue: **not visible in screenshot**.

### 3.2 Top cities
Delhi ranks first with 5,022 orders (16.74%), followed by Bengaluru with 4,501 (15.00%) and Mumbai with 3,929 (13.10%). The three displayed shares total 44.84%.

### 3.3 Express delivery
Pune has the highest late express-order percentage at 28.22% (723 orders with non-null delivery duration). The next two cities are Delhi at 8.13% and Gurugram at 8.05%.

### 3.4 Fever & Cold sales growth
North leads with 92.44% growth, followed by Central (62.85%), West (49.05%), South (29.14%), and East (23.14%). All five regions have positive growth in the displayed output.

### 3.5 Product substitution
Diabetes has the highest displayed customer-savings total (275,291.91). Cardiac has the highest switched percentage (18.63%). Fever & Cold has the largest total item count (9,343) among the five displayed categories and the lowest switched percentage (14.87%).

## 4. Recommendations
- Investigate Pune's express delivery delays.
- Monitor stock and fulfilment in high-order cities.
- Study the drivers of North region Fever & Cold growth.
- Validate substitution pricing assumptions and customer outcomes.
- Capture all Q1 result grids in the final project evidence.

## 5. Limitations
- The Q1 screenshot exposes only the AOV output.
- Q3 counts only non-null delivery durations because `COUNT(MINUTES_TAKEN)` excludes nulls.
- Q4 uses an inclusive October 31 upper bound; with DATETIME values this can exclude part of October 31.
- Q5 savings are an estimate based on the price fields in the SQL. Their interpretation requires confirming the source-data definitions.
- These are descriptive results; they do not establish why a metric changed.

## 6. Evidence
Original screenshots are stored in the `screenshots/` directory. Transcribed output tables are stored as CSV files in `results/`.

---
**Author: ADIT GOSWAMI**
