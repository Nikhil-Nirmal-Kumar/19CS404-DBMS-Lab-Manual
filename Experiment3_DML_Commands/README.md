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
--
Update the 'Selling_Price' to add 10% extra margin for all products supplied by the supplier with id 6.

PRODUCTS TABLE

name               type
-----------------  ---------------
product_id         INT
product_name       VARCHAR(100)
category           VARCHAR(50)
cost_price         DECIMAL(10,2)
sell_price         DECIMAL(10,2)
reorder_lvl        INT
quantity           INT
supplier_id        INT

```sql
UPDATE PRODUCTS
SET sell_price=ROUND(sell_price*1.1)
WHERE supplier_id=6;
```

**Output:**

<img width="1192" height="558" alt="image" src="https://github.com/user-attachments/assets/a3e6b2f5-7162-4000-b9e3-9db06403bcc4" />


**Question 2**
---
Write a SQL statement to Update the grade of all customers in Chennai city as  5. 

Customer table (customer_id,cust_name,city,grade,salesman_id)

```sql
UPDATE customer
SET grade=5
WHERE city='Chennai';
```

**Output:**

<img width="1177" height="467" alt="image" src="https://github.com/user-attachments/assets/74f9c391-28fb-41c9-8630-6713a86fb656" />


**Question 3**
---
Write a SQL query to reduce the reorder level by 30% where cost price is more than 50 and quantity in stock is less than 100 in the products table.

Products Table 

name          type       
----------    ---------- 
product_id     INT PRIMARY KEY        
product_name   VARCHAR(10) 
category       VARCHAR(50) 
cost_price     DECIMAL(10) 
sell_price     DECIMAL(10) 
reorder_lvl    INT        
quantity       INT        
supplier_id    INT               

```sql
UPDATE Products
SET reorder_lvl=reorder_lvl*0.7
WHERE cost_price>50 AND quantity<100;  
```

**Output:**

<img width="1183" height="440" alt="image" src="https://github.com/user-attachments/assets/80f8d449-40d6-4887-8864-8a54d0e48527" />


**Question 4**
---
Update the total selling price to quantity sold multiplied by updated selling price per unit where product id is 10 in the sales table.

SALES TABLE
name               type
-----------------  ---------------
sale_id            INT
sale_date          DATE
product_id         INT
quantity           INT
sell_price         DECIMAL(10,2)
total_sell_price   DECIMAL(10,2)

```sql
UPDATE sales
SET total_sell_price=quantity*sell_price
WHERE product_ID=10;
```

**Output:**

<img width="1176" height="488" alt="image" src="https://github.com/user-attachments/assets/e482261f-b204-4387-a43f-7815513a7fb9" />


**Question 5**
---
Write a SQL statement to update the product_name as 'Grapefruit' whose product_id is 4 in the products table.

products table

---------------
product_id
product_name
category_id
availability

```sql
UPDATE products
SET product_name='Grapefruit'
WHERE product_id=4;
```

**Output:**

<img width="1185" height="222" alt="image" src="https://github.com/user-attachments/assets/f357171d-d9eb-4a4b-a101-6ea57d4c0bdb" />


**Question 6**
---
Write a SQL query to Delete All Doctors whose ID ranges from 2 to 4.

Sample table: Doctors

attributes : doctor_id, first_name, last_name, specialization

```sql
delete from doctors
where doctor_id>1 and doctor_id<5;
```

**Output:**

<img width="1182" height="776" alt="image" src="https://github.com/user-attachments/assets/fdc01207-131a-4670-bf93-cb94aebd3906" />


**Question 7**
---
Write a SQL query to Delete customers from 'customer' table where 'AGENT_CODE' is either 'A003' or 'A008'.

Sample table: Customer

```sql
DELETE FROM customer
WHERE AGENT_CODE='A003' OR AGENT_CODE='A008';
```

**Output:**

<img width="760" height="762" alt="image" src="https://github.com/user-attachments/assets/1df2f222-6a6b-4cad-a1f3-e64ed83c0867" />


**Question 8**
---
Write a SQL query to Delete customers from 'customer' table where 'CUST_NAME' has exactly 6 characters.

Sample table: Customer

```sql
DELETE FROM customer
WHERE LENGTH(CUST_NAME)=6;
```

**Output:**

<img width="1178" height="732" alt="image" src="https://github.com/user-attachments/assets/94f8d3b7-c3b2-453b-af31-9d0ab5e7e5aa" />


**Question 9**
---
Write a SQL query to Delete All Doctors with a NULL Last Name

Sample table: Doctors

attributes : doctor_id, first_name, last_name, specialization

```sql
DELETE FROM doctors
WHERE last_name IS NULL;
```

**Output:**

<img width="1185" height="706" alt="image" src="https://github.com/user-attachments/assets/737cf937-06b9-4d05-a741-b17a2dc09ada" />


**Question 10**
---
Write a SQL query to Delete customers from 'customer' table where 'GRADE' is less than 2.

 
Sample table: Customer

```sql
DELETE FROM customer
WHERE GRADE<2;
```

**Output:**

<img width="762" height="537" alt="image" src="https://github.com/user-attachments/assets/eb4bed2a-236b-49f4-88a3-f5b27f138327" />

## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
