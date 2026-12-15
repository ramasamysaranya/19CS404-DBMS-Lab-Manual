# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
<img width="1023" height="731" alt="image" src="https://github.com/user-attachments/assets/ee8fee97-6fbe-4b3b-97eb-714c6ead6dce" />


```
SELECT *
FROM customer
WHERE customer_id = (
    SELECT salesman_id - 2001
    FROM salesman
    WHERE name = 'Mc Lyon'
);
```

**Output:**
<img width="1275" height="337" alt="image" src="https://github.com/user-attachments/assets/30eaebf4-3ca9-4633-a442-9d663dfd9bfd" />


**Question 2**
<img width="1285" height="750" alt="image" src="https://github.com/user-attachments/assets/46ab46a9-6743-4dd2-9264-4d74f21b620e" />


```
SELECT ord_no, purch_amt, ord_date, salesman_id
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id
    FROM salesman
    WHERE commission = (
        SELECT MAX(commission)
        FROM salesman
    )
);
```

**Output:**
<img width="1261" height="493" alt="image" src="https://github.com/user-attachments/assets/df056fb9-d847-4876-8fa8-db38e6d5172a" />


**Question 3**
<img width="1022" height="742" alt="image" src="https://github.com/user-attachments/assets/31e6819b-e5b0-428b-a411-de6880ce70b0" />


```
SELECT *
FROM CUSTOMERS
WHERE AGE < 30;
```

**Output:**
<img width="1285" height="602" alt="image" src="https://github.com/user-attachments/assets/0fd00fb2-f8c8-4c45-b71f-9c1e718a9f4b" />


**Question 4**
<img width="1077" height="533" alt="image" src="https://github.com/user-attachments/assets/def05447-621c-4013-9047-a33856646f62" />


```
SELECT name, city
FROM customer
WHERE city IN (
    SELECT city
    FROM customer
    WHERE id IN (3, 7)
);
```

**Output:**

<img width="972" height="470" alt="image" src="https://github.com/user-attachments/assets/3b2f9dd3-8dd7-4e6e-8149-a03bf526c5ef" />

**Question 5**
<img width="1210" height="635" alt="image" src="https://github.com/user-attachments/assets/751a04d5-6c56-4a08-a69c-f1a4d2d9a84c" />


```
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE purch_amt > (
    SELECT AVG(purch_amt)
    FROM orders
    WHERE ord_date = '2012-10-10'
);
```

**Output:**
<img width="1265" height="451" alt="image" src="https://github.com/user-attachments/assets/8869a263-f00b-4df5-934f-c8d47d178be9" />


**Question 6**
<img width="1083" height="626" alt="image" src="https://github.com/user-attachments/assets/c1cb87b9-1049-4387-bac5-7b510bfccc16" />


```
SELECT *
FROM CUSTOMERS
WHERE SALARY = 1500;
```

**Output:**
<img width="1282" height="375" alt="image" src="https://github.com/user-attachments/assets/2347b1f5-0098-48d6-9591-053a61aeedaa" />


**Question 7**
<img width="1110" height="677" alt="image" src="https://github.com/user-attachments/assets/9a5d5352-28ff-4e85-9e54-ba2c26bdfbca" />


```
SELECT *
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 250000
);

```

**Output:**

<img width="1287" height="545" alt="image" src="https://github.com/user-attachments/assets/2ff95682-49bd-43b9-8148-40e217bcbbca" />


**Question 8**
<img width="968" height="633" alt="image" src="https://github.com/user-attachments/assets/439a1e06-24f2-4818-b1ed-2df7f9de6821" />


```
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi';
```

**Output:**

<img width="1280" height="348" alt="image" src="https://github.com/user-attachments/assets/e881f36a-532c-4c67-97c8-9c5b5a27caac" />


**Question 9**
<img width="1252" height="552" alt="image" src="https://github.com/user-attachments/assets/7d7fe5a0-8ef4-4186-95e8-c03cef986567" />


```
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id
    FROM orders
    WHERE customer_id = 3007
);
```

**Output:**
<img width="1291" height="495" alt="image" src="https://github.com/user-attachments/assets/fc156e2d-1d3e-4c52-b913-4e24b7218c34" />


**Question 10**
<img width="1280" height="672" alt="image" src="https://github.com/user-attachments/assets/bd5293ba-6ace-4fb9-af05-0e5bcaf5d21f" />


```
SELECT student_name, grade
FROM GRADES AS g1
WHERE grade = (
    SELECT MAX(grade)
    FROM GRADES AS g2
    WHERE g1.subject = g2.subject
);
```

**Output:**
<img width="992" height="452" alt="image" src="https://github.com/user-attachments/assets/c91321c3-548f-45d5-9fe2-dafba27a5c00" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
