# SQL Learning Repository

A collection of SQL practice programs and MySQL notes recorded across multiple sessions.

## Repository Contents

| File | Topic | Status |
| --- | --- | --- |
| `prog10.txt` | Practice program | Empty |
| `session31.txt` | DDL commands | Added |
| `session32.txt` | DML commands and aggregate queries | Added |
| `session33.txt` | Sorting, grouping, filtering, and aggregation | Added |
| `session34.txt` | Upcoming practice | Empty |
| `session35.txt` | Upcoming practice | Empty |
| `session36.txt` | Upcoming practice | Empty |
| `session37.txt` | Upcoming practice | Empty |

## Topics Covered

### Data Definition Language (DDL)

The DDL examples cover:

- Creating and using databases
- Listing databases and tables
- Creating tables and defining constraints
- Describing table structures
- Adding, modifying, and renaming columns
- Renaming tables
- Truncating tables
- Dropping tables and databases

```sql
CREATE DATABASE first_session;
USE first_session;

CREATE TABLE student (
  student_id INT PRIMARY KEY,
  student_name VARCHAR(50) NOT NULL,
  student_enroll_no INT UNIQUE,
  age INT,
  course VARCHAR(20)
);
```

### Data Manipulation Language (DML)

The DML examples include:

- Inserting single and multiple rows
- Selecting specific columns
- Filtering rows with `WHERE`
- Sorting results with `ORDER BY`
- Updating one or multiple columns
- Deleting records
- Renaming tables
- Safely managing updates and deletes

```sql
INSERT INTO employ (emp_name, salary, age, gender, department)
VALUES ('Deepak Singh', 100000, 23, 'Male', 'Data Science');

UPDATE employ
SET department = 'Manager', salary = 123456789
WHERE emp_name = 'Kinjal Singh';

DELETE FROM employ
WHERE emp_name = 'Deepak Singh';
```

### Filtering and Operators

Examples demonstrate:

- `AND` and `OR` conditions
- `BETWEEN`
- `IN` and `NOT IN`
- `DISTINCT`
- `WHERE` clauses

```sql
SELECT *
FROM phone_data
WHERE processor_brand IN ('snapdragon', 'exynos', 'dimensity');

SELECT DISTINCT brand_name
FROM phone_data
WHERE price > 50000;
```

### Sorting and Limiting Results

Examples include:

- Descending and ascending sorting
- Sorting by multiple columns
- Returning the highest or lowest values
- Using `LIMIT` and offset syntax
- Finding the second-largest or worst-rated record

```sql
SELECT brand_name, model, num_rear_cameras + num_front_cameras AS total_cameras
FROM phone_data
ORDER BY total_cameras DESC
LIMIT 5;
```

### Aggregate Functions and Grouping

The notes cover:

- `AVG`, `SUM`, `MAX`, `MIN`, and `COUNT`
- Counting distinct values
- Grouping by one or multiple columns
- `HAVING` for filtering aggregated results
- Combining `WHERE`, `GROUP BY`, `HAVING`, and `ORDER BY`

```sql
SELECT brand_name,
       COUNT(*) AS phone_count,
       AVG(price) AS average_price,
       AVG(rating) AS average_rating
FROM phone_data
GROUP BY brand_name
HAVING phone_count > 20
ORDER BY average_rating DESC;
```

## Practice Dataset

Several queries in `session32.txt` and `session33.txt` use a table named `phone_data`. The original imported table is referenced as `smartphones_cleaned_v6 (1)`, which is renamed to `phone_data` for the exercises.

The dataset exercises use fields such as:

- `brand_name` and `model`
- `price`, `rating`, and `ram_capacity`
- `processor_brand` and `screen_size`
- `battery_capacity` and `refresh_rate`
- `primary_camera_rear`
- `has_5g`, `has_nfc`, `has_ir_blaster`, and `fast_charging_available`
- `extended_memory_available`

## How to Use

1. Open MySQL Workbench or another MySQL-compatible SQL environment.
2. Run the statements in `session31.txt` for DDL practice.
3. Run the statements in `session32.txt` for DML and filtering practice.
4. Run the statements in `session33.txt` for sorting, grouping, and aggregate queries.
5. Import a compatible smartphone dataset before running `phone_data` examples.

## Note

The practice files contain classroom-style SQL examples and may include reserved names, comments, or commands with MySQL-specific syntax. Review each statement before running it, and enable or disable safe-update mode when required.
