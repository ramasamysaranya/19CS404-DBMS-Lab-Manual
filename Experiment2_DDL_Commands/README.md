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
--
-- Create a table named Student with RollNo, Name and Age columns.

```
sql

CREATE TABLE Student (
    RollNo INTEGER,
    Name TEXT,
    Age INTEGER
);

-- Verify the result
PRAGMA table_info(Student);
```

**Output:**
```

cid | name   | type    | notnull | dflt_value | pk
----+--------+---------+---------+------------+---
0   | RollNo | INTEGER | 0       | NULL       | 0 
1   | Name   | TEXT    | 0       | NULL       | 0 
2   | Age    | INTEGER | 0       | NULL       | 0 
```
**Question 2**
---
--Add an Address column to the Student table.

```
sql

ALTER TABLE Student ADD COLUMN Address TEXT;

PRAGMA table_info(Student);
```

**Output:**
```
cid | name    | type    | notnull | dflt_value | pk
----+---------+---------+---------+------------+---
0   | RollNo  | INTEGER | 0       | NULL       | 0 
1   | Name    | TEXT    | 0       | NULL       | 0 
2   | Age     | INTEGER | 0       | NULL       | 0 
3   | Address | TEXT    | 0       | NULL       | 0 
```

**Question 3**
---
--Rename Address to City, then remove the Age column.

```
sql

ALTER TABLE Student RENAME COLUMN Address TO City;
ALTER TABLE Student DROP COLUMN Age;

PRAGMA table_info(Student);
```

**Output:**
```
cid | name   | type    | notnull | dflt_value | pk
----+--------+---------+---------+------------+---
0   | RollNo | INTEGER | 0       | NULL       | 0 
1   | Name   | TEXT    | 0       | NULL       | 0 
2   | City   | TEXT    | 0       | NULL       | 0 

```
**Question 4**
---
-- Change the declared data type of RollNo from INTEGER to TEXT using a table rebuild.

```
sql

BEGIN;
CREATE TABLE Student_new (
    RollNo TEXT,
    Name TEXT,
    City TEXT
);
INSERT INTO Student_new (RollNo, Name, City)
SELECT CAST(RollNo AS TEXT), Name, City FROM Student;
DROP TABLE Student;
ALTER TABLE Student_new RENAME TO Student;
COMMIT;

-- Verify the result
PRAGMA table_info(Student);
```

**Output:**
```
cid | name   | type | notnull | dflt_value | pk
----+--------+------+---------+------------+---
0   | RollNo | TEXT | 0       | NULL       | 0 
1   | Name   | TEXT | 0       | NULL       | 0 
2   | City   | TEXT | 0       | NULL       | 0 
```

**Question 5**
---
-- Rename the Student table to StudentDetails.

```
sql

ALTER TABLE Student RENAME TO StudentDetails;

SELECT name FROM sqlite_master WHERE type = 'table' AND name = 'StudentDetails';

```

**Output:**
```
name          
--------------
StudentDetails
```
**Question 6**
---
-- Drop the StudentDetails table and verify that it no longer exists.

```
sql

DROP TABLE StudentDetails;

SELECT COUNT(*) AS remaining_tables FROM sqlite_master WHERE type = 'table' AND name = 'StudentDetails';

```

**Output:**
```
remaining_tables
----------------
0               
```
**Question 7**
---
--Create an Employee table with a PRIMARY KEY and a NOT NULL constraint.

```
sql

CREATE TABLE Employee (
    EmpID INTEGER PRIMARY KEY,
    EmpName TEXT NOT NULL
);
INSERT INTO Employee VALUES (101, 'Arun');
INSERT INTO Employee VALUES (102, 'Priya');


SELECT * FROM Employee ORDER BY EmpID;

```

**Output:**
```
EmpID | EmpName
------+--------
101   | Arun   
102   | Priya  

```
**Question 8**
---
--Create a Product table with UNIQUE and CHECK constraints.

```
sql

CREATE TABLE Product (
    ProductID INTEGER PRIMARY KEY,
    ProductName TEXT NOT NULL UNIQUE,
    Price REAL NOT NULL CHECK (Price > 0)
);
INSERT INTO Product VALUES (1, 'Keyboard', 800);
INSERT INTO Product VALUES (2, 'Mouse', 500);

SELECT * FROM Product ORDER BY ProductID;

```

**Output:**
```
ProductID | ProductName | Price
----------+-------------+------
1         | Keyboard    | 800.0
2         | Mouse       | 500.0

```

**Question 9**
---
--Create Department and Staff tables with a FOREIGN KEY relationship.
```
sql

CREATE TABLE Department (
    DeptID INTEGER PRIMARY KEY,
    DeptName TEXT NOT NULL
);
CREATE TABLE Staff (
    StaffID INTEGER PRIMARY KEY,
    StaffName TEXT NOT NULL,
    DeptID INTEGER NOT NULL,
    FOREIGN KEY (DeptID) REFERENCES Department(DeptID)
);
INSERT INTO Department VALUES (10, 'CSE');
INSERT INTO Staff VALUES (1, 'Kavin', 10);

-- Verify the result
SELECT * FROM Staff ORDER BY StaffID;

```

**Output:**
```
StaffID | StaffName | DeptID
--------+-----------+-------
1       | Kavin     | 10    
```
**Question 10**
---
Create a Course table with a DEFAULT value for Status.
-- 
```
sql

CREATE TABLE Course (
    CourseID INTEGER PRIMARY KEY,
    CourseName TEXT NOT NULL,
    Status TEXT DEFAULT 'Active'
);
INSERT INTO Course (CourseID, CourseName) VALUES (1, 'DBMS');

-- Verify the result
SELECT * FROM Course ORDER BY CourseID;

```

**Output:**
```
CourseID | CourseName | Status
---------+------------+-------
1        | DBMS       | Active
```

## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
