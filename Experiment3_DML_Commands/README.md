# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
<img width="1227" height="737" alt="image" src="https://github.com/user-attachments/assets/aab78d7d-0383-4d4d-a747-eebcadf67844" />


```
UPDATE EMPLOYEES
SET
    salary = salary + 500,
    email = 'updated'
WHERE 
    job_id = 'SA_REP'
    AND commission_pct > 0.15;
```

**Output:**

<img width="1235" height="600" alt="image" src="https://github.com/user-attachments/assets/2f5da31d-3cfc-4d01-ae15-3cafba603427" />

**Question 2**
<img width="1228" height="632" alt="image" src="https://github.com/user-attachments/assets/14408300-d42f-4eba-a06e-c680a9e35a1e" />

```
UPDATE purchases
SET per_unit_price = 25,
    total_price = quantity * 25
WHERE purchase_date = '2022-08-15'
  AND product_id = 12;
```

**Output:**

<img width="1232" height="562" alt="image" src="https://github.com/user-attachments/assets/5e597246-4343-4b05-af18-9b30f08d8698" />

**Question 3**
<img width="1093" height="312" alt="image" src="https://github.com/user-attachments/assets/b2a0a9ed-cb9b-4711-9d78-f1edf9a1452c" />


```
UPDATE Products
SET sell_price = sell_price * 1.10
WHERE category = 'Bakery';
```

**Output:**

<img width="1236" height="532" alt="image" src="https://github.com/user-attachments/assets/23cb8182-f46a-4939-af4a-a2b365d15760" />

**Question 4**
<img width="976" height="462" alt="image" src="https://github.com/user-attachments/assets/a4328ec8-95fc-4949-8229-eb4fdc8fba5e" />


```
UPDATE suppliers
SET supplier_name = UPPER(supplier_name)
WHERE  contact_person  LIKE '%Singh%';
```

**Output:**

<img width="1230" height="455" alt="image" src="https://github.com/user-attachments/assets/2d9d052b-d9fe-4ca1-8e64-4bb603d50fab" />


**Question 5**
<img width="1223" height="643" alt="image" src="https://github.com/user-attachments/assets/6c9ebfab-f915-4ca3-9bb6-4cb172eced26" />


```
UPDATE employees
SET  salary = 8000
WHERE  employee_id = 105 AND salary < 5000
```

**Output:**

<img width="1225" height="261" alt="image" src="https://github.com/user-attachments/assets/c583c444-852b-4e02-8beb-2f9b96751929" />


**Question 6**
<img width="1243" height="746" alt="image" src="https://github.com/user-attachments/assets/a073e3b8-2ba6-420c-ba6a-04c7c2aefd36" />


```
DELETE FROM  customer
WHERE AGENT_CODE IN ('A003','A008');
```

**Output:**

<img width="1236" height="752" alt="image" src="https://github.com/user-attachments/assets/19f17846-4be8-4fdf-955b-c0a1d55ecf3e" />


**Question 7**
<img width="1240" height="507" alt="image" src="https://github.com/user-attachments/assets/d57a107c-1138-47ba-bb84-5d2b7a8721b7" />


```
DELETE FROM customer
WHERE GRADE % 2 <> 0;
```

**Output:**

<img width="1235" height="438" alt="image" src="https://github.com/user-attachments/assets/d7ff19ed-1c09-4ec6-ae14-8c74da33d9fb" />


**Question 8**
<img width="1228" height="736" alt="image" src="https://github.com/user-attachments/assets/aa3a6b1f-cb8e-46f0-8f3f-fe0faf92c03d" />


```
DELETE FROM customer
WHERE GRADE = 2;
```

**Output:**
<img width="1225" height="592" alt="image" src="https://github.com/user-attachments/assets/5bd69531-0daf-49e9-a848-059074fe87a5" />


**Question 9**
<img width="1272" height="477" alt="image" src="https://github.com/user-attachments/assets/a3da8817-1e05-4594-b132-ce1241473d6b" />



```
SELECT * FROM EmployeeInfo LIMIT 5 OFFSET 4;
```

**Output:**
<img width="1227" height="247" alt="image" src="https://github.com/user-attachments/assets/9eca6a57-8fae-46cc-b81c-c4995ea97648" />



**Question 10**
<img width="1236" height="491" alt="image" src="https://github.com/user-attachments/assets/a2a0df66-7a0f-4c4b-9567-3a2a5d4d0cf8" />


```
DELETE FROM Customer
WHERE(GRADE = 3 OR AGENT_CODE = 'A008')
  AND OUTSTANDING_AMT < 5000;
```

**Output:**

<img width="1233" height="412" alt="image" src="https://github.com/user-attachments/assets/dc521e14-9bbd-4c43-8959-ae568614ddd5" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
