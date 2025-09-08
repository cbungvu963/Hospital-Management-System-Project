# Hospital Management — Assignment 2 (README)

> This README summarizes the entire contents of the source (the project/report PDF) you provided. It describes the database schema, sample data, stored procedures, triggers, example results/screenshots, and quick setup instructions so the repository is ready-to-run on MS SQL Server.

---

## Table of contents

1. Overview
2. Project goals
3. Technologies / RDBMS
4. Database schema (summary of main tables)
5. Sample data
6. Key stored procedures (summary)
7. Key triggers (summary)
8. Screenshots / ERD / example outputs
9. Quick deployment steps
10. Suggested repository layout
11. Notes & next steps

---

## 1. Overview

This project is a Hospital Management database system built as part of the Database Systems course assignment. The solution includes full DDL (table definitions and constraints), DML (sample `INSERT` statements), stored procedures (for common business operations), triggers (to enforce business rules and automatic updates), example calls and screenshots demonstrating results.&#x20;

---

## 2. Project goals

 Design a relational database model that supports core hospital workflows.
 Implement strong integrity constraints (PKs, FKs, check constraints).
 Provide seed/sample data for testing.
 Implement stored procedures for validated data operations (insert/update/delete, scheduled insertion, payroll update, etc.).
 Implement triggers to keep business logic consistent (e.g., room occupancy counts, prescription totals, date-based restrictions).

---

## 3. Technologies / RDBMS

All SQL code uses T-SQL dialect and SQL Server constructs (`GO`, `NVARCHAR`, `FORMAT`, `GETDATE()`), so the repository is intended to run on Microsoft SQL Server / Azure SQL (e.g., via SSMS or Azure Data Studio).&#x20;

---

## 4. Database schema — main tables (summary)

The report contains `CREATE TABLE` statements for a comprehensive set of entities. Main tables include:

 `nhan_vien` — employees (id, CCCD, name, gender, address, email, salary, birthdate, phone, `is_delete`).&#x20;
 `bac_si`, `bang_cap_bac_si` — doctors and their qualifications.&#x20;
 `dieu_duong` — nurses.&#x20;
 `benh_nhan` — patients (id, CCCD, name, contact, gender, dob, phone).&#x20;
 `the_bhyt` — health insurance card details.&#x20;
 `thong_tin_theo_doi_suc_khoe` — health monitoring logs (weight, height, blood pressure, BMI).&#x20;
 `lan_di_benh_vien`, `loai_dich_vu`, `lan_su_dung_dich_vu` — visit events and service usage.&#x20;
 Service detail tables: `dich_vu_kham_benh`, `dich_vu_xet_nghiem`, `dich_vu_noi_soi`, `dich_vu_sieu_am`, `dich_vu_chup_ct_xquang`, etc.&#x20;
 Prescription-related: `don_thuoc`, `thuoc`, `don_thuoc_gom_thuoc`.&#x20;
 Accommodation/room management: `dich_vu_luu_tru`, `phong_benh`, `phong_benh_duoc_su_dung_tai_dich_vu_luu_tru`, `ngay_phong_benh_duoc_su_dung_tai_dich_vu_luu_tru`.&#x20;
 Schedule: `lich_lam_viec` (work shifts), `lich_hen_kham` (patient appointments).&#x20;

> The PDF includes full `CREATE TABLE` statements with column data types, PKs, FKs and CHECK constraints for all listed tables.&#x20;

---

## 5. Sample data

The report provides many `INSERT` statements to seed the database with realistic sample rows for testing and screenshots. Example datasets include employees, doctors, patients, insurance cards, visits, service records, prescriptions, rooms and room usage records. Use these `INSERT` blocks to populate the database for functional testing and demonstration.&#x20;

---

## 6. Key stored procedures (summary)

The PDF contains several stored procedures used by the application. Notable ones:

 `insert_nhan_vien` — insert employee with validation rules: duplicate id check, address must indicate Vietnam, email format and length, minimum age 18, phone format; returns a descriptive error message if validation fails. Example usage and result are included.&#x20;

 `update_luong_nhan_vien` — update an employee’s salary by a percent increase (validates > 0 and ≤ 100); returns new salary.&#x20;

 `delete_nhan_vien` — soft-delete via `is_delete` flag after verifying existence.&#x20;

 `InsertLichLamViec_Sang` / `InsertLichLamViec_Chieu` — generate morning/afternoon work shifts for a doctor across a date range; the report includes `EXEC` examples generating schedules for multiple doctors.&#x20;

 Additional reporting/utility procedures are present (examples to aggregate appointments, services per doctor, etc.). Each procedure in the PDF is accompanied by sample calls and DBMS output screenshots.

---

## 7. Key triggers (summary)

The report implements several triggers to enforce business rules and to maintain derived data automatically:

 Room occupancy triggers:

   `Insert_SoLuongBenhNhan_phongBenh` — when a room-usage record is inserted, checks booking validity (`Ngay_ket_thuc` not expired) and room capacity; increases `So_luong_benh_nhan_hien_tai` if valid, otherwise aborts with a message.&#x20;
   `UpdateDeleteSoLuongBenhNhan_phongBenh` — handles `UPDATE`/`DELETE` on room usage; adjusts occupancy and enforces rules on changes of end-date or deletion.&#x20;

 Prescription triggers:

   Triggers on `don_thuoc_gom_thuoc` to validate insert/delete operations within allowed time windows (e.g., within 7 days of consultation), ensure quantities are positive, and recalculate the parent `don_thuoc.Tong_tien_thuoc` on insert/update/delete.&#x20;

 Other triggers:

   Automatic updates for related totals and counts (e.g., update total billing, keep room daily usage consistent) with error handling messages and `ROLLBACK` when business rules are violated.&#x20;

> Each trigger in the PDF is provided with full T-SQL `CREATE TRIGGER` code and example transactions that demonstrate both success and failure cases.

---

## 8. Screenshots, ERD and example outputs

The report contains multiple screenshots showing table contents before/after operations, example outputs of stored procedure executions and trigger messages, plus images of the database tables and ERD diagrams. These screenshots are suitable to include in a `screenshots/` folder for documentation.&#x20;

---

## 9. Quick deployment steps (summary)

These steps assume SQL Server (SSMS / Azure Data Studio):

1. Open SSMS (or Azure Data Studio) and connect to your SQL Server instance.
2. Run:

   ```sql
   CREATE DATABASE assignment2;
   GO
   SET DATEFORMAT dmy;
   USE assignment2;
   GO
   ```
3. Run the DDL script(s) that create tables and constraints (the PDF includes full `CREATE TABLE` scripts).&#x20;
4. Run the DML script(s) to insert sample data.&#x20;
5. Create stored procedures and triggers (run `CREATE PROCEDURE` and `CREATE TRIGGER` blocks in the PDF).
6. Execute provided `EXEC` examples to validate behavior (example calls and outputs are in the PDF).

---
