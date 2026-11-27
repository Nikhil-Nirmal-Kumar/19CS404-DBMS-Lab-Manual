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
--
What is the count of male and female patients?
Sample table: Patients Table

```sql
SELECT Gender, COUNT(*) as TotalPatients
FROM Patients
GROUP BY Gender;
```

**Output:**

<img width="737" height="355" alt="image" src="https://github.com/user-attachments/assets/fdd4717e-2e04-42ea-9164-3a3785d26e0b" />


**Question 2**
---
What is the average dosage prescribed for each medication?
Sample tablePrescriptions Table

```sql
SELECT Medication, AVG(Dosage) as AvgDosage
from Prescriptions
GROUP BY Medication;
```

**Output:**

<img width="800" height="741" alt="image" src="https://github.com/user-attachments/assets/c2cb51b9-f706-43ea-a088-1740b587dd78" />


**Question 3**
---
How many prescriptions were written for each medication?
Sample tablePrescriptions Table

```sql
SELECT Medication , COUNT(*) as TotalPrescriptions
FROM Prescriptions
GROUP BY Medication;
```

**Output:**

<img width="907" height="728" alt="image" src="https://github.com/user-attachments/assets/f96d95b3-3047-48e5-8f1f-fa331760eb79" />


**Question 4**
---
Write a SQL query to find the number of employees whose age is greater than 32.
Sample table: employee

```sql
SELECT COUNT(*) AS COUNT
FROM employee
WHERE AGE>32;
```

**Output:**

<img width="435" height="286" alt="image" src="https://github.com/user-attachments/assets/fa30686a-5ba3-4c43-9498-b891a94b969c" />


**Question 5**
---
Write a SQL query to find Who has the highest income among employee living in California?
Table: employee

```sql
SELECT name, max(income)
FROM employee
WHERE city='California';
```

**Output:**

<img width="657" height="298" alt="image" src="https://github.com/user-attachments/assets/5f3c5c55-56a7-4638-8246-8f84ecd809cc" />


**Question 6**
---
Write a SQL query to find the total number of unique cities in the customer table?
Table: customer

```sql
SELECT COUNT(DISTINCT(city)) as unique_cities
FROM customer;
```

**Output:**

<img width="442" height="296" alt="image" src="https://github.com/user-attachments/assets/b7a6b955-2e42-4f7d-b101-c53ebc7f9971" />


**Question 7**
---
Write a SQL query to find What is the age difference between the youngest and oldest employee in the company.
Table: employee

```sql
SELECT (MAX(age)-MIN(age)) as age_difference
from employee;
```

**Output:**

<img width="460" height="302" alt="image" src="https://github.com/user-attachments/assets/1e2777d7-8504-445a-9608-dfd098812851" />


**Question 8**
---
Write the SQL query that achieves the grouping of data by age, calculates the minimum income for each age group, and includes only those age groups where the minimum income is less than 400,000.
Sample table: employee

```sql
SELECT age, MIN(income)
FROM employee
GROUP BY age
HAVING MIN(income)<400000;
```

**Output:**

!<img width="596" height="372" alt="image" src="https://github.com/user-attachments/assets/bcae57bf-68ec-4515-8de5-3b08d558eb0b" />


**Question 9**
---
Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the average age for each group, and excludes groups where the average age is not less than 24.
Sample table: customer1

```sql
SELECT (age/5)*5 AS age_group, AVG(age)
FROM customer1
GROUP BY (age/5)*5
HAVING AVG(age)<24;
```

**Output:**

<img width="591" height="292" alt="image" src="https://github.com/user-attachments/assets/4a972e6f-76a1-460c-9225-0db36c822280" />


**Question 10**
---
Which cities (addresses) in the "customer1" table have an average salary lesser than Rs. 15000
Sample table: customer1


```sql
SELECT address,AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary)<15000;
```

**Output:**

<img width="625" height="587" alt="image" src="https://github.com/user-attachments/assets/1eecd8fc-60b3-4309-aadf-07aef1ff0643" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
