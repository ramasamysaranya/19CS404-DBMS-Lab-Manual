# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
<img width="1270" height="407" alt="image" src="https://github.com/user-attachments/assets/1433744a-4444-4f60-b02f-dbd5bcc9ec14" />


```
SELECT c.cust_name
FROM customer AS c
LEFT JOIN orders AS o
ON c.customer_id = o.customer_id
WHERE o.purch_amt < 100;
```

**Output:**

<img width="851" height="475" alt="image" src="https://github.com/user-attachments/assets/435ee549-23c5-4c80-9a15-cb23deac9fb4" />


**Question 2**
<img width="1268" height="742" alt="image" src="https://github.com/user-attachments/assets/dfb25b74-dc3e-43e8-af3f-df8b09a5bff9" />


```
SELECT c.cust_name, c.city, o.ord_no, o.ord_date,
       o.purch_amt AS "Order Amount"
FROM customer AS c
LEFT JOIN orders AS o
ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**

<img width="1276" height="733" alt="image" src="https://github.com/user-attachments/assets/0a4a163a-9da4-4677-bb8e-96b7770f6dc5" />


**Question 3**
<img width="1157" height="602" alt="image" src="https://github.com/user-attachments/assets/64c3fb88-102d-45c1-bf35-562ec1476b65" />


```
SELECT s.name AS Salesman, c.cust_name, c.city
FROM salesman AS s
INNER JOIN customer AS c
ON s.city = c.city;
```

**Output:**
<img width="1220" height="646" alt="image" src="https://github.com/user-attachments/assets/c7962a48-1556-43fe-8eb3-423e1159f155" />

**Question 4**
<img width="1257" height="583" alt="image" src="https://github.com/user-attachments/assets/7cb4f446-deb8-46d6-9aab-74ff42feae40" />


```
SELECT p.first_name, s.*
FROM patients AS p
INNER JOIN surgeries AS s
ON p.patient_id = s.patient_id
WHERE p.first_name = 'Alice';
```

**Output:**
<img width="1278" height="430" alt="image" src="https://github.com/user-attachments/assets/dc38c485-d821-4f27-9ecf-08f5a9e6d785" />


**Question 5**
<img width="1287" height="437" alt="image" src="https://github.com/user-attachments/assets/2cc51902-1fb4-4bb5-9aa7-4c299f74434d" />

```
SELECT s.name, c.cust_name, c.city, c.grade, c.salesman_id
FROM salesman AS s
LEFT JOIN customer AS c
ON s.salesman_id = c.salesman_id
WHERE c.salesman_id IN (
    SELECT salesman_id
    FROM customer
    GROUP BY salesman_id
    HAVING COUNT(*) > 1
)
ORDER BY s.salesman_id ASC, c.customer_id ASC;
```

**Output:**

<img width="1246" height="582" alt="image" src="https://github.com/user-attachments/assets/f3e8903a-0fb8-44a7-9802-386ca541398a" />


**Question 6**
<img width="1357" height="627" alt="image" src="https://github.com/user-attachments/assets/6fc8b122-4238-4fff-8e12-bc40fe225344" />


```
SELECT c.cust_name AS "Customer Name", c.city,
       s.name AS Salesman, s.commission
FROM customer AS c
INNER JOIN salesman AS s
ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="1238" height="756" alt="image" src="https://github.com/user-attachments/assets/5c1c3b2c-7c5e-425f-9fea-1b89c37e3e79" />


**Question 7**
<img width="1290" height="732" alt="image" src="https://github.com/user-attachments/assets/56db63e4-1e9e-49ad-ac14-5fa321529019" />


```
SELECT p.first_name AS patient_name,
       d.first_name AS doctor_name
FROM patients AS p
INNER JOIN doctors AS d
ON p.doctor_id = d.doctor_id
WHERE p.discharge_date IS NULL;
```

**Output:**
<img width="998" height="462" alt="image" src="https://github.com/user-attachments/assets/62cbc88f-06ef-462b-95df-cb46cdb029c1" />


**Question 8**
<img width="1255" height="672" alt="image" src="https://github.com/user-attachments/assets/3843f670-bb8e-4c8a-8cfb-3f4b90d7f149" />


```
SELECT p.*
FROM patients AS p
INNER JOIN appointments AS a
ON p.patient_id = a.patient_id
WHERE a.appointment_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**Output:**
<img width="1272" height="427" alt="image" src="https://github.com/user-attachments/assets/95ea1c78-2049-4998-bd7c-9fbbe4c90369" />


**Question 9**
<img width="1270" height="611" alt="image" src="https://github.com/user-attachments/assets/73498cc1-664f-433f-a929-25c64ddfec00" />


```
SELECT c.cust_name, c.city, c.grade,
       s.name AS Salesman, s.city
FROM customer AS c
INNER JOIN salesman AS s
ON c.salesman_id = s.salesman_id
ORDER BY c.customer_id ASC;
```

**Output:**

<img width="1270" height="666" alt="image" src="https://github.com/user-attachments/assets/5e5eb4f7-2e8c-451c-beea-a25ffdc78f2e" />


**Question 10**
<img width="1267" height="727" alt="image" src="https://github.com/user-attachments/assets/18c12e79-cbfa-4576-954a-490fcb3b0088" />


```
SELECT o.ord_no, o.purch_amt, o.ord_date,
       c.cust_name, c.city AS customer_city, c.grade,
       s.name AS salesman_name, s.city AS salesman_city,
       s.commission
FROM orders AS o
INNER JOIN customer AS c
ON o.customer_id = c.customer_id
INNER JOIN salesman AS s
ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1291" height="762" alt="image" src="https://github.com/user-attachments/assets/5d312e87-338a-4018-95f5-2271f2306abb" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
