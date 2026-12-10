# DESRMS Database – PostgreSQL Backend

The PostgreSQL database for **DESRMS – Digital Examination and Student Results
Management System**, the group's OOP 1 desktop application (Python, PyQt6).

> DCOMP 114 Database Systems – Final Group Project
> Limkokwing University of Creative Technology, Sierra Leone · Semester 03 (2026/27)
> Front-end application repository: <https://github.com/Eworld1/ExamResultSystem>

![Physical model](physical_model/physical_model.png)

---

## Contents

1. [What this database does](#1-what-this-database-does)
2. [Repository contents](#2-repository-contents)
3. [Setup](#3-setup)
4. [Database design](#4-database-design)
5. [Advanced PostgreSQL features](#5-advanced-postgresql-features)
6. [How the database supports the OOP 1 application](#6-how-the-database-supports-the-oop-1-application)
7. [SQL queries for the presentation](#7-sql-queries-for-the-presentation)
8. [Testing results](#8-testing-results)
9. [Group members](#9-group-members)

---

## 1. What this database does

It stores everything the DESRMS application manages: **departments, students,
courses, examinations, scores, the grading scale, administrator accounts and
an activity log**.

Its main design idea is that **only raw scores are stored**. Percentage,
grade and pass/fail are always *calculated* from the score, the examination's
maximum marks and the configurable grading scale. Changing the grading scale
therefore updates every result instantly and no grade can ever be out of date.

Business rules are enforced **inside the database**, so they hold even if
someone bypasses the application:

- a score can never be negative or higher than the examination's maximum marks;
- each student has at most one result per examination;
- a course with examinations, or an examination with results, cannot be deleted;
- deleting a student removes their results;
- passwords can only be stored as hashes, never as plain text.

## 2. Repository contents

| Brief requirement | Where |
|---|---|
| Physical model | [`physical_model/physical_model.png`](physical_model/physical_model.png) (also `.pdf`, `.svg`) and [`physical_model/data_dictionary.md`](physical_model/data_dictionary.md) |
| Script that creates the database and tables | [`sql/00_create_database.sql`](sql/00_create_database.sql), [`sql/01_schema.sql`](sql/01_schema.sql) |
| Sample data | [`sql/02_seed_data.sql`](sql/02_seed_data.sql) – **fictional demonstration data** |
| SQL queries used in the project | [`sql/03_queries.sql`](sql/03_queries.sql) |
| Views, indexes, stored procedures, triggers | [`sql/01_schema.sql`](sql/01_schema.sql) – see [section 5](#5-advanced-postgresql-features) |
| Transactions (BEGIN, COMMIT, ROLLBACK) | [`sql/04_transactions_demo.sql`](sql/04_transactions_demo.sql) |
| Database testing results | [`sql/05_constraint_tests.sql`](sql/05_constraint_tests.sql), [`testing/TESTING_RESULTS.md`](testing/TESTING_RESULTS.md), raw output in [`testing/outputs/`](testing/outputs/) |
| Backend screenshots | [`screenshots/`](screenshots/) |

## 3. Setup

**Requirements:** PostgreSQL 14 or newer (tested on 16; the group uses 18).

Run these in order from this folder. On Windows, if `psql` is not recognised,
use the full path, e.g. `"C:\Program Files\PostgreSQL\18\bin\psql.exe"`, or
open each file in **pgAdmin → Query Tool** and press **Execute (F5)**.

```bash
psql -U postgres -f sql/00_create_database.sql                 # 1. create desrms_db
psql -U postgres -d desrms_db -f sql/01_schema.sql             # 2. tables, views, functions, procedures, triggers, indexes
psql -U postgres -d desrms_db -f sql/02_seed_data.sql          # 3. demonstration data
psql -U postgres -d desrms_db -f sql/05_constraint_tests.sql   # 4. expect 12 lines starting with PASS
psql -U postgres -d desrms_db -f sql/03_queries.sql            # 5. all project queries (changes are rolled back)
psql -U postgres -d desrms_db -f sql/04_transactions_demo.sql  # 6. transactions (2 errors are expected)
```

Scripts 4, 5 and 6 leave the data exactly as it was. Running
`01_schema.sql` again **deletes all data** and rebuilds the structure.

**Demonstration logins** (for the application): `admin` / `Admin@123`
(super administrator) and `staff` / `Staff@123` (administrator). Only PBKDF2
hashes of these passwords are stored.

## 4. Database design

### 4.1 Entities and relationships

| Entity | Key | Relationship |
|---|---|---|
| `departments` | `department_id` | One department **has many** students and **offers many** courses |
| `students` | `student_id` (e.g. `STU-2026-0001`) | One student **receives many** results |
| `courses` | `course_id` (`course_code` unique) | One course **is assessed by many** examinations |
| `examinations` | `exam_id` | One examination **produces many** results |
| `results` | `result_id` (`student_id` + `exam_id` unique) | Links students and examinations (many-to-many) |
| `grading_scale` | `grade_id` | Used to calculate each result's grade |
| `administrators` | `admin_id` | One administrator **records many** results and **performs many** logged actions |
| `activity_log` | `log_id` | Audit trail |

The full list of columns, data types and constraints is in the
[data dictionary](physical_model/data_dictionary.md).

### 4.2 Normalisation (up to 3NF)

- **1NF** – every column holds one value; names are split into `first_name`
  and `last_name`; there are no repeating groups such as `score1, score2`.
- **2NF** – every table has a single-column primary key, so no column can
  depend on only part of a key. (`results` uses `result_id`; the pair
  `student_id + exam_id` is kept unique by a constraint.)
- **3NF** – no column depends on another non-key column:
  - the department **name** is stored once in `departments`, not in every student or course row;
  - `results` does **not** store `course_id` – the course is reached through the examination;
  - `results` does **not** store percentage or grade – they depend on the score, the maximum
    marks and the grading scale, and are calculated by `v_result_details`.

### 4.3 Delete rules

| Relationship | Rule | Reason |
|---|---|---|
| student → results | `ON DELETE CASCADE` | Results mean nothing without the student |
| examination → results | `ON DELETE RESTRICT` | Prevents losing a whole class's marks by mistake |
| course → examinations | `ON DELETE RESTRICT` | A course with examinations cannot disappear |
| department → students / courses | `ON DELETE RESTRICT` | No orphaned records |
| administrator → results / activity_log | `ON DELETE SET NULL` | History is kept when an account is removed |

## 5. Advanced PostgreSQL features

All of these are defined in [`sql/01_schema.sql`](sql/01_schema.sql) (line numbers in brackets).

| Feature | Name | What it does |
|---|---|---|
| **Sequence + function** | `student_number_seq`, `generate_student_id()` (48–50) | Generates unique IDs such as `STU-2026-0001`, safe when two users register at once |
| **Trigger** | `trg_results_score_within_max` (296–315) | Refuses a score above the examination's maximum marks |
| **Trigger** | `trg_exam_max_marks_guard` (322–341) | Refuses lowering maximum marks below a recorded score |
| **Triggers** (5) | `trg_*_updated_at` (264–288) | Keep `updated_at` correct automatically |
| **View** | `v_result_details` (352) | Every result with percentage, grade, remark and PASS/FAIL, using `LEFT JOIN LATERAL` on the grading scale |
| **View** | `v_course_statistics` (407) | Per course: examinations, students assessed, average, pass rate |
| **View** | `v_student_performance` (426) | Per student: results taken, average, passed, failed |
| **Indexes** | `idx_students_names`, `idx_students_department`, `idx_courses_department`, `idx_exams_course`, `idx_results_exam`, `idx_activity_created` (393–398) | Faster searching and joining (plus the automatic primary-key and unique indexes) |
| **Function** | `fn_grade_for(percentage)` (448) | Grade letter for any percentage from the configurable scale |
| **Function** | `fn_student_average(student_id)` (459) | A student's average percentage |
| **Stored procedure** | `sp_record_result(student, exam, score, admin)` (476) | Inserts or updates a score **and** writes the activity log – all or nothing |
| **Stored procedure** | `sp_promote_students(level, department, admin, INOUT count)` (516) | Moves every student at one level to the next; returns how many |
| **Transactions** | [`sql/04_transactions_demo.sql`](sql/04_transactions_demo.sql); the application wraps every change in a transaction | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` / `ROLLBACK TO SAVEPOINT` |

Examples:

```sql
SELECT fn_grade_for(79.5);                       -- B
SELECT fn_student_average('STU-2026-0001');      -- 85.63
SELECT * FROM v_course_statistics;
CALL sp_record_result('STU-2026-0005', 3, 40, 1);    -- use an exam_id from query B2
CALL sp_promote_students(100, NULL, 1, NULL);        -- returns p_promoted
```

## 6. How the database supports the OOP 1 application

| Application feature | Database support |
|---|---|
| Administrator login and access control | `administrators` (hashed passwords, `role`, `is_active`, `last_login`) |
| Dashboard totals, charts and recent activity | Aggregates over `v_result_details`; `activity_log` |
| Student / course / examination management | `students`, `courses`, `examinations` with constraints matching the forms' validation |
| Automatic student ID | `generate_student_id()` default, returned with `INSERT … RETURNING` |
| Results with automatic percentage, grade, pass/fail | `results` + `v_result_details` + `grading_scale` |
| Configurable grading scale | `grading_scale` table, replaced in one transaction from the app |
| Reports (student, course, examination, ranking) | `v_result_details`; ranking uses `GROUP BY`, `FILTER` and `RANK() OVER (...)` |

**How Python connects** (application files in the front-end repository):

- `database/connection.py` – a **psycopg2 connection pool**; a `transaction()`
  context manager that **COMMITs** on success and **ROLLs BACK** on any error;
  PostgreSQL errors are translated into readable messages for the screens.
- `database/database_manager.py` – every SQL statement the app uses, always
  with `%s` **parameters** (never string joining), which prevents SQL injection.
  Each change and its activity-log entry run in the same transaction.
- Connection settings come from a `.env` file that is **not** uploaded to GitHub.

## 7. SQL queries for the presentation

[`sql/03_queries.sql`](sql/03_queries.sql) has numbered, commented queries that
group members can run live:

| Section | Contents |
|---|---|
| A | SELECT, WHERE, ORDER BY, ILIKE search |
| B | Joins, including 4-table joins and LEFT JOINs that find missing data |
| C | GROUP BY, HAVING, FILTER, RANK() window function, dashboard totals |
| D | Full CRUD – INSERT, SELECT, UPDATE, DELETE – inside BEGIN … ROLLBACK |
| E | Views, functions, stored procedures, trigger demonstration, indexes, EXPLAIN |
| F | The queries the Python application runs |

## 8. Testing results

Summary (full details in [`testing/TESTING_RESULTS.md`](testing/TESTING_RESULTS.md)):

- Schema created with **0 errors** and can be re-run.
- Constraint tests: **12 / 12 PASS** – every invalid change refused.
- All project queries ran with **0 errors**; data unchanged afterwards.
- Transactions: COMMIT, ROLLBACK, error handling and SAVEPOINT behaved as expected.
- Application integration tests: **102 / 102 passed**.

## 9. Group members

| Name | Student ID | Main responsibility |
|---|---|---|
| Momoh Mansaray | 905006420 | Database and models |
| Festus Amadu Kamara | 905006404 | Controllers, services and reports |
| Fuhad Dumbuya | 905006450 | PyQt6 interface |
| Unis Junior Dumbuya | 905005390 | Database |
| Veronica Bullie | 905005884 | Reports |
| Precious A Sandy | 905005189 | Models |

Examiner: **Sheik Umar Kanu** – DCOMP 114 Database Systems.

Released under the MIT Licence – see [`LICENSE`](LICENSE). All data in this
repository is fictional demonstration data.
