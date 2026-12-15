# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
<img width="1130" height="590" alt="image" src="https://github.com/user-attachments/assets/88f2d291-306e-4d41-b915-eb9d4534a0d0" />

**Output:**
<img width="1238" height="468" alt="image" src="https://github.com/user-attachments/assets/6f7ae658-3682-4d19-b6a6-49f024a40fc5" />

**Question 2**
<img width="1237" height="577" alt="image" src="https://github.com/user-attachments/assets/a9665481-8978-4199-9d9e-08e816e91f06" />

**Output:**
<img width="1237" height="480" alt="image" src="https://github.com/user-attachments/assets/359a77a2-b850-4fa4-a157-f787b0c2ff5b" />

**Question 3**
<img width="1238" height="692" alt="image" src="https://github.com/user-attachments/assets/a4c658e5-8952-4666-b86e-11f4f66f9e0e" />

**Output:**
<img width="1212" height="353" alt="image" src="https://github.com/user-attachments/assets/36e6b04a-ba7c-46b4-a2a1-6f0fd2eb1341" />


**Question 4**
<img width="990" height="513" alt="image" src="https://github.com/user-attachments/assets/793c996f-cf02-4ea4-8c87-b75bde8e37aa" />


**Output:**
<img width="1227" height="372" alt="image" src="https://github.com/user-attachments/assets/2d57b240-09c1-4b4d-82b9-b5db4989193c" />


**Question 5**
<img width="1012" height="573" alt="image" src="https://github.com/user-attachments/assets/0bf4e2b3-f3a2-4c51-9e96-01260ff28885" />


**Output:**
<img width="1223" height="460" alt="image" src="https://github.com/user-attachments/assets/d08a8864-75ad-4e4b-ac2c-5cd704800bfb" />


**Question 6**
<img width="1232" height="561" alt="image" src="https://github.com/user-attachments/assets/e3b77f87-bb8a-4af7-8fdc-ea41c521cd54" />


**Output:**
<img width="1240" height="387" alt="image" src="https://github.com/user-attachments/assets/a97f878a-9bc4-4176-9df9-667ca1bd9456" />


**Question 7**
<img width="1032" height="533" alt="image" src="https://github.com/user-attachments/assets/e24034dc-d677-4ef0-81e9-c0b7e6f586f5" />


**Output:**
<img width="1222" height="357" alt="image" src="https://github.com/user-attachments/assets/43970b80-57d2-43fb-9220-c3596521b661" />



**Question 8**
<img width="1108" height="403" alt="image" src="https://github.com/user-attachments/assets/86042bf1-bec2-4e27-895a-89c051531d1d" />


**Output:**
<img width="1225" height="327" alt="image" src="https://github.com/user-attachments/assets/f25a3ec9-0f26-4ac5-9413-e8a4f810f056" />


**Question 9**
<img width="1210" height="607" alt="image" src="https://github.com/user-attachments/assets/a6a3b486-d172-4691-b369-45641fb199d8" />


**Output:**
<img width="1232" height="372" alt="image" src="https://github.com/user-attachments/assets/2148d6e8-ef26-49e3-8715-df08e84e7122" />


**Question 10**
<img width="1022" height="582" alt="image" src="https://github.com/user-attachments/assets/e642ab5b-9ebd-4b4b-89c0-766382b8607f" />


**Output:**
<img width="1233" height="380" alt="image" src="https://github.com/user-attachments/assets/2048861e-c114-48f0-8163-ed6bb7ebbfbf" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
