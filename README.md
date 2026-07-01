# 🏥 Health Analysis SQL Project

A comprehensive SQL portfolio project analyzing a healthcare database — covering patients, admissions, doctors, and provinces. This repository contains **34 real-world SQL queries** demonstrating data filtering, aggregation, joins, string manipulation, conditional logic, and reporting techniques applied to a healthcare dataset.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Database Schema](#-database-schema)
- [Skills Demonstrated](#-skills-demonstrated)
- [Getting Started](#-getting-started)
- [Query Highlights](#-query-highlights)
- [Full Query List](#-full-query-list)
- [Tech Stack](#-tech-stack)
- [License](#-license)

---

## 🩺 Overview

This project simulates a **hospital / clinic health records system**, using SQL to answer common analytical and operational questions a healthcare data analyst might face — such as identifying diagnosis trends, patient demographics, admission patterns, and doctor specialties.

The database `health_analysis` includes the following core tables:

| Table | Description |
|---|---|
| `patients` | Patient demographic and biometric data (name, gender, birth date, height, weight, allergies, city, province) |
| `admissions` | Hospital admission records (admission/discharge dates, diagnosis, attending doctor) |
| `doctors` | Doctor information including specialty |
| `province_names` | Lookup table mapping province IDs to full province names |

---

## 🗂 Database Schema

```
patients            admissions              doctors             province_names
------------        ------------------      --------------      -----------------
patient_id (PK)      patient_id (FK)         doctor_id (PK)      province_id (PK)
first_name           admission_date          first_name          province_name
last_name            discharge_date          last_name
gender                diagnosis               specialty
birth_date            attending_doctor_id (FK)
height
weight
allergies
city
province_id (FK)
```

---

## 💡 Skills Demonstrated

- ✅ Filtering with `WHERE`, `LIKE`, `BETWEEN`, `IN`
- ✅ Handling `NULL` values and data cleaning with `UPDATE`
- ✅ String functions — `CONCAT`, `UPPER`, `LOWER`, `LENGTH`
- ✅ Date functions — `YEAR()`, `DAY()`
- ✅ Aggregate functions — `COUNT`, `SUM`, `MAX`, `MIN`
- ✅ `GROUP BY` and `HAVING` for grouped analysis
- ✅ `INNER JOIN` across multiple tables
- ✅ `UNION` to combine result sets
- ✅ `CASE WHEN` conditional logic
- ✅ Subqueries
- ✅ Custom bucketing / grouping logic (e.g. weight groups)
- ✅ Calculated fields (e.g. BMI-based obesity flag)

---

## 🚀 Getting Started

1. **Clone or download** this repository.
2. Open your preferred SQL client (MySQL Workbench, DBeaver, etc.).
3. Run the setup commands to create and select the database:

   ```sql
   CREATE DATABASE health_analysis;
   USE health_analysis;
   ```

4. Import your `patients`, `admissions`, `doctors`, and `province_names` table data.
5. Run any query from `sql_queries.sql` to explore the dataset.

---

## 🔍 Query Highlights

Here are a few standout queries from the project:

**Find the tallest patient**
```sql
SELECT first_name, last_name, height
FROM patients
WHERE height = (SELECT MAX(height) FROM patients);
```

**Flag obese patients using BMI**
```sql
SELECT patient_id, weight, height,
  CASE
    WHEN weight / POWER(height / 100, 2) >= 30 THEN 1
    ELSE 0
  END AS isObese
FROM patients;
```

**Patients diagnosed with Epilepsy by Dr. Lisa**
```sql
SELECT p.patient_id, p.first_name, p.last_name, d.specialty
FROM patients p
JOIN admissions a ON p.patient_id = a.patient_id
JOIN doctors d ON a.attending_doctor_id = d.doctor_id
WHERE a.diagnosis = 'Epilepsy' AND d.first_name = 'Lisa';
```

---

## 📖 Full Query List

| # | Task |
|---|---|
| 1 | Patients with gender 'M' |
| 2 | Patients without allergies |
| 3 | First names starting with 'C' |
| 4 | Patients weighing 100–120 |
| 5 | Replace null allergies with 'NKA' |
| 6 | Concatenated full name |
| 7 | Patient name + full province name |
| 8 | Count of patients born in 2010 |
| 9 | Tallest patient |
| 10 | Patients by specific IDs |
| 11 | Total admissions |
| 12 | Same-day admission & discharge |
| 13 | Admissions count for a specific patient |
| 14 | Unique cities in province 'NS' |
| 15 | Patients with height > 160 & weight > 70 |
| 16 | Unique birth years, ascending |
| 17 | First names occurring only once |
| 18 | Names starting/ending in 's', 6+ chars |
| 19 | Patients diagnosed with Dementia |
| 20 | Names ordered by length, then alphabetically |
| 21 | Count of male vs. female patients |
| 23 | Patients admitted multiple times for same diagnosis |
| 24 | Patient count per city |
| 25 | Combined patient/doctor role list |
| 26 | Allergies ranked by popularity |
| 27 | Patients born in the 1970s |
| 28 | Formatted "LASTNAME,firstname" list |
| 29 | Provinces with total height ≥ 7,000 |
| 30 | Weight range for last name 'Maroni' |
| 31 | Admissions per day of month |
| 32 | Patients grouped by weight bracket |
| 33 | BMI-based obesity flag |
| 34 | Epilepsy patients under Dr. Lisa |

---

## 🛠 Tech Stack

- **SQL Dialect:** MySQL
- **Domain:** Healthcare / Clinical Data Analysis
- **Tools:** MySQL Workbench / DBeaver / any standard SQL IDE

---

## 📄 License

This project is intended for educational and portfolio purposes. Feel free to fork, adapt, and build upon it.

---

<p align="center">
  <i>Built with 🩺 for exploring healthcare data through SQL</i>
</p>
