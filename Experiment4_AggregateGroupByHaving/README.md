# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
<img width="1232" height="492" alt="image" src="https://github.com/user-attachments/assets/237c0b15-ea01-4603-93aa-ca2bc02d9920" />


```
SELECT 
    strftime('%Y-%m',Date) AS Month,
    COUNT(*) AS TotalRecords
FROM MedicalRecords
GROUP BY Month
ORDER BY Month;
```

**Output:**

<img width="943" height="440" alt="image" src="https://github.com/user-attachments/assets/02339766-8219-42ad-b174-b59997814934" />


**Question 2**
<img width="1237" height="558" alt="image" src="https://github.com/user-attachments/assets/562f1a44-e4b6-49f1-80ef-f850090975b4" />


```
SELECT PatientID, COUNT(*) AS TotalRecords
FROM MedicalRecords
GROUP BY PatientID
ORDER BY PatientID;
```

**Output:**

<img width="907" height="670" alt="image" src="https://github.com/user-attachments/assets/28450f42-c815-44b2-9888-c96000c15705" />


**Question 3**
<img width="1133" height="580" alt="image" src="https://github.com/user-attachments/assets/6b3898d5-7b3a-42a0-8869-0c3e17e99776" />


```
SELECT
    Specialty,
    Gender,
    COUNT(*) AS TotalDoctors
FROM
    Doctors
GROUP BY 
    Specialty,
    Gender
ORDER BY
    Specialty,
    Gender;
```

**Output:**

<img width="1220" height="672" alt="image" src="https://github.com/user-attachments/assets/e38b9e03-93ab-476c-b407-ced52ad46893" />


**Question 4**
<img width="1270" height="505" alt="image" src="https://github.com/user-attachments/assets/72b5ff79-0864-4e37-a86c-83c9a3debc1b" />


```
SELECT COUNT(*) AS COUNT
FROM customer;
```

**Output:**

<img width="1178" height="312" alt="image" src="https://github.com/user-attachments/assets/eebde074-84dc-41a9-8a91-135d089b1dfe" />


**Question 5**
<img width="1118" height="467" alt="image" src="https://github.com/user-attachments/assets/b6eae0cd-1f03-451a-81e4-9432681280a8" />


```
SELECT name, email, LENGTH(email) AS min_email_length
FROM customer
ORDER BY LENGTH(email) ASC
LIMIT 1;
```

**Output:**

<img width="1160" height="325" alt="image" src="https://github.com/user-attachments/assets/9d54abc7-d7ef-4d7c-8d95-8ba84ce30d96" />


**Question 6**
<img width="991" height="468" alt="image" src="https://github.com/user-attachments/assets/e0b076d7-862a-49f3-9906-e18ac4b1fe7f" />


```
SELECT AVG(LENGTH(name)) AS avg_name_length
FROM customer
WHERE city = 'Chennai';
```

**Output:**

<img width="552" height="237" alt="image" src="https://github.com/user-attachments/assets/9668f55a-fee8-46fe-b3e3-a88f1ada2fc3" />


**Question 7**
<img width="1185" height="502" alt="image" src="https://github.com/user-attachments/assets/44474cb2-39a9-4e44-9858-27f3617b6f6a" />


```
SELECT SUM(workhour) AS "Total working hours" FROM employee1;
```

**Output:**

<img width="800" height="323" alt="image" src="https://github.com/user-attachments/assets/05abc658-f4a3-4e38-bf14-e6648f4bfab0" />


**Question 8**
<img width="1217" height="608" alt="image" src="https://github.com/user-attachments/assets/841e4a82-12be-4455-b744-e9eab3eece31" />


```
SELECT (age-age%5) AS age_group,
    MAX(salary)
FROM customer1
GROUP BY age_group
HAVING MAX(salary) > 8000
ORDER BY age_group;
```

**Output:**
<img width="1215" height="362" alt="image" src="https://github.com/user-attachments/assets/cfe608fb-d21f-4462-a861-3d09125abaee" />


**Question 9**
<img width="1170" height="527" alt="image" src="https://github.com/user-attachments/assets/d3d2d9d8-e1d5-477b-8f71-91be33a639e8" />


```
SELECT category_id, count(product_name)
FROM products
GROUP BY category_id
HAVING min(category_id) < 3;
```

**Output:**

<img width="941" height="372" alt="image" src="https://github.com/user-attachments/assets/b0e805d3-1407-4855-aa6d-34624e89d656" />


**Question 10**
<img width="1202" height="462" alt="image" src="https://github.com/user-attachments/assets/5c6de0d4-a928-4ded-b606-baad5d3b588b" />


```
SELECT occupation, AVG(workhour)
FROM employee1
GROUP BY occupation
HAVING AVG(workhour) BETWEEN 10 AND 12;
```

**Output:**

<img width="1230" height="405" alt="image" src="https://github.com/user-attachments/assets/0db8fee1-8420-4065-b059-7fab523271c8" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
