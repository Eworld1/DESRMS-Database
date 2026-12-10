# DESRMS Database – Testing Results

These are the results of running every script in `sql/` on a **new, empty
database**, in order. The full output of each script (every query and its
result) is saved in [`outputs/`](outputs/).

| | |
|---|---|
| Date of test run | 10 December 2026 |
| PostgreSQL version used for this run | 16.15 |
| Group's own computer | PostgreSQL 18.6 – re-run the scripts there and add screenshots (see below) |
| Features used | All available from PostgreSQL 14 onwards (procedures with `INOUT`, `FILTER`, window functions, `LATERAL`) |

## 1. Summary

| Script | What it tests | Result |
|---|---|---|
| `00_create_database.sql` | Creates `desrms_db` | ✅ Created |
| `01_schema.sql` | 8 tables, 1 sequence, 6 functions (3 for triggers), 2 procedures, 7 triggers, 3 views, 6 extra indexes | ✅ 0 errors · also runs cleanly a **second time** (re-runnable) |
| `02_seed_data.sql` | Demonstration data in one transaction | ✅ 4 departments, 2 administrators, 5 grade bands, 10 students, 6 courses, 8 examinations, 21 results |
| `05_constraint_tests.sql` | 12 attempts to save **bad** data + 3 checks that **good** data works | ✅ **12 / 12 PASS** (every bad change refused), 3 / 3 behaved as expected, data unchanged (ROLLBACK) |
| `03_queries.sql` | 40+ queries: SELECT, joins, aggregation, CRUD, views, functions, procedures, indexes | ✅ 0 errors · data unchanged afterwards |
| `04_transactions_demo.sql` | COMMIT, ROLLBACK, error handling, SAVEPOINT, procedure atomicity | ✅ 2 **expected** errors shown on purpose · data unchanged afterwards (4 departments, 21 results) |

In addition, the Python application's automated tests (`python -m pytest`
in the DESRMS application repository) passed **102 / 102**, including 7 tests
of the views, functions and stored procedures in this repository.

## 2. Constraint tests (`05_constraint_tests.sql`)

Each test tries to save something that must be refused. **PASS** means
PostgreSQL refused it.

| # | Attempt | Refused by | Result |
|---|---|---|---|
| 1 | Two students with the same email | `students_email_key` (UNIQUE) | ✅ PASS |
| 2 | Student level 250 | `chk_student_level` (CHECK) | ✅ PASS |
| 3 | Email `not-an-email` | `chk_student_email` (CHECK) | ✅ PASS |
| 4 | Student in department 9999 | `fk_student_department` (FOREIGN KEY) | ✅ PASS |
| 5 | Student without a first name | NOT NULL | ✅ PASS |
| 6 | Score 75 on a 50-mark exam | `trg_results_score_within_max` (TRIGGER) | ✅ PASS |
| 7 | Negative score | `chk_result_score` (CHECK) | ✅ PASS |
| 8 | Second result for the same student and exam | `uq_one_result_per_student_exam` (UNIQUE) | ✅ PASS |
| 9 | Lower max marks from 50 to 40 when a score of 44 exists | `trg_exam_max_marks_guard` (TRIGGER) | ✅ PASS |
| 10 | Delete a course that has examinations | `fk_exam_course` (ON DELETE RESTRICT) | ✅ PASS |
| 11 | Delete an examination that has results | `fk_result_exam` (ON DELETE RESTRICT) | ✅ PASS |
| 12 | Save a plain-text password | `chk_admin_password_format` (CHECK) | ✅ PASS |

Checks that valid operations work:

| # | Operation | Expected | Actual |
|---|---|---|---|
| 13 | Insert a student without an ID | ID generated automatically | `STU-2026-0016` ✅ (numbers 11–15 were used up by the rejected inserts above – sequences guarantee *unique*, not gap-free, numbers) |
| 14 | Delete a student who has a result | Result deleted too (CASCADE) | 0 results left ✅ |
| 15 | Move grade D from 50% to 40% | 44% changes from F/FAIL to D/PASS with no result edited | F/FAIL → D/PASS ✅ |

## 3. Advanced features (`03_queries.sql`, section E)

| Feature | Test | Result |
|---|---|---|
| View `v_result_details` | Top 5 results with percentage, grade, status | ✅ Calculated correctly |
| View `v_course_statistics` | PROG211 | ✅ 2 examinations, 4 students, 66.75% average, 75% pass rate |
| View `v_student_performance` | All students | ✅ 10 rows (students with no results included) |
| Function `fn_grade_for` | 95, 79.5, 64, 50, 49.99 | ✅ A, B, C, D, F |
| Function `fn_student_average` | `STU-2026-0001` | ✅ 85.63 |
| Procedure `sp_record_result` | 40/50 for `STU-2026-0005` | ✅ Saved as 80%, grade A, activity logged – then rolled back |
| Procedure `sp_promote_students` | Promote level 100 | ✅ Returned 2 promoted – then rolled back |
| Indexes | `pg_indexes` | ✅ Primary-key, unique and 6 named indexes listed |

## 4. Transactions (`04_transactions_demo.sql`)

| Demo | What happened | Result |
|---|---|---|
| 1. COMMIT | New department + course saved together | ✅ Both present |
| 2. ROLLBACK | All scores set to 0 inside a transaction (average 0.0), then rolled back | ✅ Average back to 67.9 |
| 3. Error | A valid and an invalid insert in one transaction | ✅ Invalid one refused, **valid one cancelled too** (0 rows) |
| 4. SAVEPOINT | Valid insert, savepoint, invalid insert, `ROLLBACK TO SAVEPOINT`, `COMMIT` | ✅ Only the valid result kept (80%, A) |
| 5. Procedure | `sp_record_result` with 75/50 | ✅ Refused; activity log unchanged (no half-finished work) |
| Clean-up | Everything added is deleted in one transaction | ✅ 4 departments, 21 results – same as the start |

## 5. Front-end integration (Python / PyQt6 application)

The DESRMS desktop application connects with psycopg2 using parameterised
queries, a connection pool and transactions. Its automated test suite runs
against a separate test copy of this database:

| Test file | Tests | Result |
|---|---|---|
| `test_database.py` | CRUD, constraints, triggers, CASCADE/RESTRICT, connection errors | ✅ 11 / 11 |
| `test_database_features.py` | Views, functions, stored procedures | ✅ 7 / 7 |
| `test_controllers.py`, `test_results_module.py`, `test_reports.py` | Business rules and reports reading this database | ✅ 16 / 16 |
| `test_gui.py` | Screens save to and read from PostgreSQL | ✅ 9 / 9 |
| All application tests | | ✅ **102 / 102** |

## 6. To add before submission: screenshots from your own computer

Run the scripts on your own PostgreSQL 18 and save screenshots in
[`../screenshots/`](../screenshots/) – see the list there. Screenshots taken on
your machine are your evidence that **you** ran the tests.
