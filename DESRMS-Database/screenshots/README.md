# Backend screenshots

The project brief asks for **screenshots of the backend**. Take them on your
own computer (Windows key + Shift + S) after running the scripts, save them
in this folder with the names below, then commit and push.

| File name | What to capture |
|---|---|
| `01_pgadmin_tables.png` | pgAdmin → desrms_db → Schemas → public → **Tables** expanded (all 8 tables) |
| `02_pgadmin_views_functions.png` | pgAdmin tree with **Views**, **Functions** and **Procedures** expanded |
| `03_erd_pgadmin.png` | pgAdmin → right-click desrms_db → **ERD For Database** (pgAdmin's own diagram) |
| `04_students_table_data.png` | Query Tool: `SELECT * FROM students;` with the results grid |
| `05_result_details_view.png` | Query Tool: `SELECT * FROM v_result_details;` |
| `06_constraint_tests.png` | Output of `sql/05_constraint_tests.sql` showing the 12 PASS lines |
| `07_trigger_refuses_score.png` | The error *"Score 75 exceeds the maximum marks…"* |
| `08_stored_procedure.png` | `CALL sp_record_result(...)` and the result it saved |
| `09_transaction_rollback.png` | Demo 2 of `sql/04_transactions_demo.sql` (average 0.0 → 67.9) |
| `10_app_connected.png` | The DESRMS app's login screen showing **"● Database ready"** |
