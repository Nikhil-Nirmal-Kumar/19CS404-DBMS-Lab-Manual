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
Create a table named Department with the following constraints:

DepartmentID as INTEGER should be the primary key.
DepartmentName as TEXT should be unique and not NULL.
Location as TEXT.

```sql
CREATE TABLE Department(
DepartmentID INTEGER PRIMARY KEY,
DepartmentName TEXT UNIQUE NOT NULL,
Location TEXT);
```

**Output:**

<img width="1185" height="268" alt="image" src="https://github.com/user-attachments/assets/2d1b9538-6cf9-4d21-9423-208873d64566" />

**Question 2**
---
create a table named jobs including columns job_id, job_title, min_salary and max_salary, and make sure that, the default value for job_title is blank and min_salary is 8000 and max_salary is NULL will be entered automatically at the time of insertion if no value assigned for the specified columns.

```sql
CREATE TABLE jobs(
job_id INTEGER,
job_title VARCHAR(50) DEFAULT '',
min_salary INTEGER DEFAULT 8000,
max_salary INTEGER DEFAULT NULL);
```

**Output:**

<img width="1183" height="317" alt="image" src="https://github.com/user-attachments/assets/9f54dfc0-5995-4d17-87de-2b348251bad6" />

**Question 3**
---
Write a SQL query to Add a new column named "discount" with the data type DECIMAL(5,2) to the "customer" table.

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id 
-------------+----------------+------------+-------+-------------
        3002 | Nick Rimando   | New York   |   100 |        5001
        3007 | Brad Davis     | New York   |   200 |        5001
        3005 | Graham Zusi    | California |   200 |        5002

        
```sql
ALTER TABLE customer ADD column discount DECIMAL(5,2);
```

**Output:**

<img width="1185" height="348" alt="image" src="https://github.com/user-attachments/assets/10706535-3d16-4283-b883-eb7a1f0252a4" />

**Question 4**
---
In the Cusomers table, insert a record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

CustomerID  Name          Address      City        ZipCode
----------  ------------  ----------   ----------  ----------
306         Diana Prince  Themyscira
307         Bruce Wayne   Wayne Manor  Gotham      10007
308         Peter Parker  Queens                   11375
 
```sql
INSERT INTO Customers(CustomerID,Name,Address,City,ZipCode) 
VALUES
(306,"Diana Prince","Themyscira",NULL,NULL),
(307,"Bruce Wayne","Wayne Mano","Gotham",10007),
(308,"Peter Parker","Queens",NULL,11375);
```

**Output:**

<img width="1185" height="285" alt="image" src="https://github.com/user-attachments/assets/599a4505-c580-408e-b300-345570958379" />

**Question 5**
---
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

```sql
INSERT INTO Books (ISBN,Title,Author,Publisher,YearPublished)
SELECT ISBN,Title,Author,Publisher,YearPublished
FROM Out_of_print_books;
```

**Output:**

<img width="1186" height="283" alt="image" src="https://github.com/user-attachments/assets/5c900ed5-00be-4373-82f9-1042800eabf4" />

**Question 6**
---
Insert a student with RollNo 201, Name David Lee, Gender M, Subject Physics, and MARKS 92 into the Student_details table.

```sql
INSERT INTO Student_details(RollNo,Name,Gender,Subject,MARKS) VALUES(201,"David Lee",'M','Physics',92);
```

**Output:**

<img width="1187" height="225" alt="image" src="https://github.com/user-attachments/assets/b24b58e9-fd5e-4b3d-9423-a4bca1d3505e" />

**Question 7**
---
Create a table named Products with the following columns:

ProductID as INTEGER
ProductName as TEXT
Price as REAL
Stock as INTEGER

```sql
CREATE TABLE Products (
ProductID INTEGER,
ProductName TEXT,
Price REAL,
Stock INTEGER);
```

**Output:**

<img width="1182" height="300" alt="image" src="https://github.com/user-attachments/assets/73ddf327-2c32-42cf-9ef3-2134aa79e317" />

**Question 8**
---
Create a table named Shipments with the following constraints:
ShipmentID as INTEGER should be the primary key.
ShipmentDate as DATE.
SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID).
OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

```sql
CREATE TABLE Shipments(
ShipmentID INTEGER PRIMARY KEY,
ShipmentDate DATE,
SupplierID INTEGER,
OrderID INTEGER,
FOREIGN KEY (SupplierID) REFERENCES Suppliers(SupplierID)
FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);
```

**Output:**

<img width="1185" height="220" alt="image" src="https://github.com/user-attachments/assets/61c1e421-abef-4ab7-aeab-6dd2a2535ac2" />

**Question 9**
---
Create a table named Employees with the following constraints:

EmployeeID should be the primary key.
FirstName and LastName should be NOT NULL.
Email should be unique.
Salary should be greater than 0.
DepartmentID should be a foreign key referencing the Departments table.

```sql
CREATE TABLE Employees(
EmployeeID INTEGER primary key,
FirstName Varchar(50) NOT NULL,
LastName Varchar(50) NOT NULL,
Email Varchar(50) UNIQUE,
Salary number CHECK(salary>0),
DepartmentID INTEGER,
FOREIGN KEY (DepartmentID) References Departments(DepartmentID));
```

**Output:**

<img width="1187" height="412" alt="image" src="https://github.com/user-attachments/assets/0ff7baed-eaae-4ece-8cfa-7fcd35882d0a" />

**Question 10**
---
Write an SQL query to add a new column salary of type INTEGER to the Employees table, with a CHECK constraint that ensures the value in this column is greater than 0.

```sql
ALTER TABLE employees
ADD Column salary INTEGER CHECK (salary>0);
```

**Output:**

<img width="1186" height="272" alt="image" src="https://github.com/user-attachments/assets/131d2791-78d5-4ae3-8c1e-5357c7de6cdd" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
