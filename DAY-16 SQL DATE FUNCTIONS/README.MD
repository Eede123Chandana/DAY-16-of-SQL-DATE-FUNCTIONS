# 📅 SQL Date Functions | Time-Based Data Analytics

## 🎯 Overview

SQL Date Functions help analysts work with date and time information for business reporting, trend analysis, and operational planning.

They are essential for analyzing daily sales, calculating monthly revenue, planning seasonal promotions, and monitoring delivery timelines.

**Objective:** Understand seven important Oracle SQL Date Functions with practical examples and business applications.

**Database:** Oracle SQL

---

## 1️⃣ What Are SQL Date Functions?

SQL Date Functions are built-in functions used to manipulate, calculate, extract, and format date-related information.

### Why They Matter

- Analyze time-based business performance.
- Calculate differences between dates.
- Generate daily and monthly reports.
- Monitor operational deadlines.
- Identify seasonal business patterns.

---

## 2️⃣ Seven Essential Date Functions

| Function | Purpose |
|---|---|
| SYSDATE | Returns current date and time |
| ADD_MONTHS() | Adds or subtracts months |
| MONTHS_BETWEEN() | Calculates difference in months |
| NEXT_DAY() | Finds the next specified weekday |
| LAST_DAY() | Returns the final day of a month |
| EXTRACT() | Retrieves year, month, or day |
| TRUNC() | Removes the time component |

---

## 3️⃣ SYSDATE – Current Date & Time

Returns the current database server date and time.

```sql
SELECT SYSDATE
FROM dual;
```

**Output:** Current date and time when executed.

### Business Application

Retrieve today's sales transactions.

```sql
SELECT *
FROM sales
WHERE sale_date >= TRUNC(SYSDATE)
  AND sale_date < TRUNC(SYSDATE) + 1;
```

---

## 4️⃣ ADD_MONTHS() – Add Months

Adds or subtracts a specified number of months.

### Example

```sql
SELECT ADD_MONTHS(
    DATE '2026-11-29', 3
) AS future_date
FROM dual;
```

**Output:** 28-Feb-2027

### Subtract Months

```sql
SELECT ADD_MONTHS(
    DATE '2026-11-29', -2
) AS previous_date
FROM dual;
```

**Output:** 29-Sep-2026

**Business Use Case:** Subscription renewals, financial planning, and delivery schedules.

---

## 5️⃣ MONTHS_BETWEEN() – Month Difference

Calculates the number of months between two dates.

```sql
SELECT MONTHS_BETWEEN(
    DATE '2026-11-29',
    DATE '2026-08-29'
) AS month_difference
FROM dual;
```

**Output:** 3

### Applications

- Customer subscription duration
- Employee tenure analysis
- Contract period calculations
- Financial reporting periods

**Note:** Partial-month differences may produce fractional values.

---

## 6️⃣ NEXT_DAY() – Find Next Weekday

Returns the next occurrence of a specified weekday after the provided date.

```sql
SELECT NEXT_DAY(
    DATE '2026-11-29', 'MONDAY'
) AS next_monday
FROM dual;
```

**Output:** 30-Nov-2026

*Weekday names depend on Oracle session language settings.*

### Business Applications

- Schedule weekly meetings.
- Calculate recurring delivery dates.
- Plan weekly operational activities.

---

## 7️⃣ LAST_DAY() – End of Month

Returns the final calendar day of the month.

```sql
SELECT LAST_DAY(
    DATE '2026-11-29'
) AS month_end
FROM dual;
```

**Output:** 30-Nov-2026

### Business Applications

- Month-end financial closing
- Monthly revenue reporting
- Billing cycle management
- Payroll calculations

---

## 8️⃣ EXTRACT() – Retrieve Date Components

Extracts specific components from a date.

### Extract Year

```sql
SELECT EXTRACT(
    YEAR FROM DATE '2026-11-29'
) AS sales_year
FROM dual;
```

**Output:** 2026

### Extract Month

```sql
SELECT EXTRACT(
    MONTH FROM DATE '2026-11-29'
) AS sales_month
FROM dual;
```

**Output:** 11

### Extract Day

```sql
SELECT EXTRACT(
    DAY FROM DATE '2026-11-29'
) AS sales_day
FROM dual;
```

**Output:** 29

**Business Use Case:** Analyze sales performance by year, month, or day.

---

## 9️⃣ TRUNC() – Remove Time

TRUNC(date) removes the time portion and returns the date at midnight by default.

```sql
SELECT TRUNC(SYSDATE)
AS current_date
FROM dual;
```

### Example

**Input:** 29-Nov-2026 10:30:00

**Output:** 29-Nov-2026 00:00:00

### Monthly Truncation

```sql
SELECT TRUNC(
    DATE '2026-11-29', 'MM'
) AS month_start
FROM dual;
```

**Output:** 01-Nov-2026

**Business Use Case:** Group transactional data into reporting periods.

---

## 🔟 Real-World Business Applications

### 📊 Daily Sales Analysis

```sql
SELECT
    TRUNC(sale_date) AS sales_day,
    SUM(revenue) AS daily_revenue
FROM sales
GROUP BY TRUNC(sale_date)
ORDER BY sales_day;
```

**Purpose:** Monitor daily revenue trends.

### 📅 Monthly Revenue Analysis

```sql
SELECT
    TRUNC(sale_date, 'MM') AS sales_month,
    SUM(revenue) AS monthly_revenue
FROM sales
GROUP BY TRUNC(sale_date, 'MM')
ORDER BY sales_month;
```

**Purpose:** Track monthly business performance.

### 🚚 Delivery Timeline Monitoring

```sql
SELECT
    order_id,
    delivery_date
FROM orders
WHERE delivery_date >= TRUNC(SYSDATE)
  AND delivery_date < TRUNC(SYSDATE) + 7;
```

**Purpose:** Identify deliveries scheduled within the next seven calendar days, including today.

### 🎯 Seasonal Campaign Analysis

```sql
SELECT
    EXTRACT(MONTH FROM sale_date)
        AS sales_month,
    SUM(revenue) AS total_revenue
FROM sales
GROUP BY EXTRACT(MONTH FROM sale_date)
ORDER BY sales_month;
```

**Purpose:** Identify seasonal sales patterns across months.

*This example combines the same month across all years in the dataset.*

---

## 1️⃣1️⃣ Important Interview Questions

**Q1. How do you fetch today's sales?**

```sql
SELECT *
FROM sales
WHERE sale_date >= TRUNC(SYSDATE)
  AND sale_date < TRUNC(SYSDATE) + 1;
```

**Q2. How do you fetch the last 7 calendar days, including today?**

```sql
SELECT *
FROM sales
WHERE sale_date >= TRUNC(SYSDATE) - 6
  AND sale_date < TRUNC(SYSDATE) + 1;
```

**Q3. How do you calculate daily revenue?**

```sql
SELECT
    TRUNC(sale_date) AS sales_day,
    SUM(revenue) AS daily_revenue
FROM sales
GROUP BY TRUNC(sale_date);
```

**Q4. What is the difference between SYSDATE and TRUNC(SYSDATE)?**

SYSDATE includes the current time, while TRUNC(SYSDATE) represents today's date at midnight.

**Q5. What does LAST_DAY() return?**

The last calendar date of the specified month.

---

## 🎯 Key Takeaways

✅ SYSDATE retrieves current date and time.

✅ ADD_MONTHS supports month-based calculations.

✅ MONTHS_BETWEEN calculates differences in months.

✅ NEXT_DAY finds upcoming weekdays.

✅ LAST_DAY identifies month-end dates.

✅ EXTRACT retrieves date components.

✅ TRUNC supports date-based grouping.

✅ Date functions are essential for reporting and trend analysis.

---

## 💡 Final Thoughts

**SQL Date Functions help transform time-based transactional records into meaningful business insights.**

They support sales analysis, financial reporting, seasonal planning, operational monitoring, and data-driven decisions.

### 🏷️ Topics

`SQL` `Oracle SQL` `Date Functions` `SYSDATE` `ADD_MONTHS` `MONTHS_BETWEEN` `NEXT_DAY` `LAST_DAY` `EXTRACT` `TRUNC` `Data Analytics` `Business Analytics`
