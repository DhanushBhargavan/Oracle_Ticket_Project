# Oracle Support Ticket Management System

[![Oracle](https://img.shields.io/badge/Database-Oracle-blue)](https://www.oracle.com/database/)
[![SQL](https://img.shields.io/badge/Query-SQL-green)](https://www.w3schools.com/sql/)

---

## Table of Contents
- [Project Overview](#project-overview)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Database Tables](#database-tables)
- [Sequences](#sequences)
- [Triggers](#triggers)
- [How to Run](#how-to-run)
- [Screenshots](#screenshots)
- [Project Highlights](#project-highlights)
- [Optional Enhancements](#optional-enhancements)

---

## Project Overview
This project simulates a **Support Ticket Management System** using **Oracle Database 11g XE**.  
It demonstrates skills in **database design, SQL scripting, sequences, triggers, and data management** — similar to real-world post-sales support operations.  

The system tracks:  
- Users raising tickets  
- Support teams assigned to resolve tickets  
- Ticket details (priority, status, description)  
- Ticket updates  
- SLA (Service Level Agreement) compliance  

---

## Technologies Used
- **Oracle Database 11g Express Edition (XE)**  
- **SQL*Plus** for executing SQL scripts  
- **SQL Scripts**: DDL, DML, sequences, triggers  
- **Screenshots** of table outputs  
- Optional: Excel / Power BI for dashboards  

---

## Project Structure

Oracle_Ticket_Project/
├─ SQL_Scripts/
│ ├─ create_tables.sql -- DDL for all tables
│ ├─ insert_data.sql -- INSERT statements
│ ├─ sequences.sql -- All sequences
│ ├─ triggers.sql -- All triggers
│ └─ format_tables.sql -- Formatting for aligned output
├─ Screenshots/
│ ├─ users_table.png
│ ├─ support_teams_table.png
│ ├─ tickets_table.png
│ ├─ ticket_updates_table.png
│ └─ sla_tracking_table.png
└─ README.md -- Project documentation


---

## Database Tables

### **1. Users Table**
- Columns: `user_id`, `username`, `email`, `role`, `created_at`  
- Example roles: Network Engineer, Database Admin  

### **2. Support Teams Table**
- Columns: `team_id`, `team_name`, `email`, `created_at`  

### **3. Tickets Table**
- Columns: `ticket_id`, `title`, `description`, `status`, `priority`, `user_id`, `team_id`, `created_at`  

### **4. Ticket Updates Table**
- Columns: `update_id`, `ticket_id`, `update_text`, `status`, `updated_at`  

### **5. SLA Tracking Table**
- Columns: `sla_id`, `ticket_id`, `response_time`, `resolution_time`, `sla_status`  

---

## Sequences
- `USERS_SEQ` → auto-increment `user_id`  
- `TEAMS_SEQ` → auto-increment `team_id`  
- `TICKETS_SEQ` → auto-increment `ticket_id`  
- `UPDATES_SEQ` → auto-increment `update_id`  
- `SLA_SEQ` → auto-increment `sla_id`  

---

## Triggers
- `USERS_BI` → Before Insert for `user_id`  
- `TEAMS_BI` → Before Insert for `team_id`  
- `TICKETS_BI` → Before Insert for `ticket_id`  
- `UPDATES_BI` → Before Insert for `update_id`  
- `SLA_BI` → Before Insert for `sla_id`  

---

## How to Run
1. Open **SQL*Plus** and connect:  
```sql
sqlplus support_user/support123@XE

2. Navigate to the SQL_Scripts folder.

3. Run scripts sequentially:
@create_tables.sql
@sequences.sql
@triggers.sql
@insert_data.sql

4. view all tables:
SELECT * FROM users;
SELECT * FROM support_teams;
SELECT * FROM tickets;
SELECT * FROM ticket_updates;
SELECT * FROM sla_tracking;