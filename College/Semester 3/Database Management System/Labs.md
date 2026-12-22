## 📘Lab 1

- **Null:** 
	- It's never tested with `=NULL`, but it's tested with `IS NULL` 
	- Null multiply with anything gives null
- **Alias:**
	- Using `AS` is optional
	- Without Double Quotes, it can't contain special characters, and the name will be Lower case by default 
	- Use Double Quotes for special characters, and customized case 
	- Double Quotes is only used for alias 
- **Distinct:** Removes duplicate rows, and is written after select, e.g. `SELET DISTINCT last_name` 
- **Between:** Inclusive range, lower limit first, e.g. `Between 250 AND 300`
- **In:** Matches any values in a list, e.g. `IN (100, 101, 102)` 
- **Like:** 
	- `%` $\to$ zero or many chars, e.g. `LIKE 'o%'` which means any data containing o as first char
	- `_` $\to$ exactly one char, e.g. `LIKE '_o%'` which means any data containing o as its second char 
- **Order by:** Always last clause, its `ASC` by default can be desending by `DESC`, e.g. `ORDER BY hire_date DESC` 

---
## 📘Lab 2

- **Single-Row Functions:**
	- **Lower:** Converts the data to lower case letters, e.g. `WHERE LOWER(last_name) = 'feil'`, same for `UPPER`, and `INITCAP` which makes each word start with Capital letter
	- **NVL:** Converts a null to an actual value, e.g. `NVL(job_id,0)`, where the value is the same data type as `job_id`, in PostgreSQL it's `COALESCE` 
	- **SYSDATE:** It's a function that returns the current date and time, e.g. `SELECT (SYSDATE-hire_date)/7`, which returns the number of weeks they worked since they started, in PostgreSQL there is no `SYSDATE`, instead `CURRENT_DATE` 
- **Group Functions:**
	- **Min & Max:** e.g. `SELECT MIN(hire_date), MAX(hire_date)`
	- **Sum:** e.g. `SELECT SUM(salary)` 
	- **Count:**
		- `SELECT COUNT(*)` counts number of rows containing duplicate and null values 
		- `SELECT COUNT(job_id)` counts number of rows with Non-Null values 
		- `SELECT COUNT(DISTINCT job_id)` counts number of distinct Non-Null values 
	- **AVG:** It discards null values by default, but can use NVL to make it count them from the sum and the value is 0, e.g. `SELECT AVG(NVL(salary,0))`
- **Group By:** When we want to calculate the sum of salary for each department, e.g. `GROUP BY department_id` 
- **Having:** It's used to put conditions on Group By data 

---
## 📘Lab 3

- **Sub-Queries:**
	- **Single Row:**
		- Operator is `=`, `<>`, `>`, `<`, `>=`, `<=` 
		- If we want the salaries of all employees which have greater than `employeeA` but all we know is the id of `employeeA`
		- So we can do a sub-query where we get the salary of `employeeA` using his id, then comparing the result with the first query 
	- **Multiple Row:**
		- Operator is `IN` 
		- Used when the return value of the sub-query is multiple rows 
- **Join:**
	- **Inner Join:**
		- If we have two tables having a common attribute, so we join them both 
		- e.g. `WHERE e.department_id=d.id` 
	- **Outer Join:**
		- If we have employees without a department, or a department that doesn't contain employees
		- e.g. `WHERE e.department_id(+) = d.id`, this means that put the employees with null that doesn't work for this department, meaning if an emplyee works for HR but not PR, so then put a new row having employee as null and the department as PR 
	- **Note:** 
		- If we have $n$ tables that we want to join, then there is $n-1$ conditions needed to join them 
		- **Cartesian Product:** It's when we don't join the tables, so every attribute from the first table gets a row with every attribute of second table 
- **Data Manipulating Language (DML):**
	- **Insert:** `INSERT INTO department_id` `VALUES (...)`, or `INSERT INTO department_id` `(id, name, code)` `VALUES (...)` 
	- **Update:** `UPDATE departments` `SET department_id = value` `WHERE condition` 
	- **Delete:** `DELETE FROM departments` `WHERE condtion` 

---
## 📘Lab 4

- **Data Definition Language (DDL):**
	- **Create:** 
		- **Data Types:**
			- `VARCHAR2()` Variable length character data 
			- `CHAR()` Fixed length character data 
			- `NUMBER(x,y)` Variable length numeric data, x for the digits count & decimal count, y is decimal digit count 
			- `DATE` Date and Time 
		- **E.g.:** 
			- `CREATE TABLE dept` `(deptno NUMBER(2),` `dname VARCHAR2(50),` `loc VARCHAR(40));` 
	- **Alter:**
		- **Add:** `ALTER TABLE dept` `ADD (job_id VARCHAR2(9));`  
		- **Modify:** `ALTER TABLE dept` `MODIFY (last_name VAECHAR2(20));` 
		- **Drop:** `ALTER TABLE dept` `DROP COLUMN job_id;` 
- **Table Constraint:**
	- **Constraints Types:**
		- `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK` 
	- **Define Constraints:**
		- **Column Constraint Level:** 
			- `CREATE TABLE dept` `(dept_id NUMBER(3) PRIMARY KEY,` `last_name VARCHAR2(50) NOT NULL UNIQUE,` `salary NUMBER(2) CHECK(salary>0));` 
		- **Table Constraint Level:**
			- `CREATE TABLE dept` `(dept_id NUMBER(3),` `last_name VARCHAR(30),` `UNIQUE(last_name)` `PRIMARY KEY(dept_id));` 
- **Sequence:**
	- **E.g.:**
		- `CREATE SEQUENCE seq_id` `START WITH 1` `INCREMENT BY 1` `MAXVALUE 200;`   
	- **Nextval:** 
		- `INSERT INTO dept VALUES(seq_id.nextval, 'Cairo',200);` 
	- **Drop:**
		- `DROP SEQUENCE seq_id;` 
- **Transaction Control Language (TCL):**
	- `COMMIT` Saves 
	- `ROLLBACK` Goes back to the last commit 
	- `SAVEPOINT A`  

---
## 📘Lab 5

- **View:**
	- It saves the commands, not the values. If the database is updated, it automatically takes from the updated version
	- `CREATE VIEW department_info AS`, then we write the query 
	- `DROP VIEW IF EXISTS department_info;`
	- `CREATE OR REPLACE VIEW department_info AS` this allows us to create a new view or replace an already existing one 
- **Materialized View:**
	- It actually runs the query at the start and stores the values
	- `CREATE MATERIALIZED VIEW department_info AS`, then the query 
	- `DROP MATERIALIZED VIEW IF EXISTS department_info;`
	- `CREATE OR REPLACE MATERIALIZED VIEW department_info AS;` 
	- **Note:**
		- As data values are stored, if the data base is updated, then materialized view still has the old database, so we need to refresh it 
		- `REFRESH MATERIALIZED VIEW department_info;` This refreshes the materialized view and keeps it upto date, but it may block other sessions, lets say for example we have person A which is refreshing the view, then we have person B which tries to access the materialized view, so it gets blocked till the refresh is finished 
		- `REFRESH MATERIALIZED VIEW CONCURRENTLY department_info` this allows person A to refresh, and not block person B while he tries to access the database during refreshing, But it needs a unique index to access the changes, 
		- `CREATE UNIQUE INDEX department_info_id ON depatrment_info (department_id);` 
		- Both Refresh and Refresh Concurrently execute the queries again, but Refresh deletes all old values and reassign the new values, while Concurrently, sees the changed values only (using the unique index) and updates them 

---
## 📘Lab 6

- **PL/pgSQL:**
	- It's an extension to SQL that helps in data manipulation and query statements
	- **Structure:**
		- `DO`
		 `$$`
		 `DECLARE` (Optional)
		 `BEGIN` (Mandatory)
	     `EXCEPTION` (Optional)
	     `END;` 
	     `$$;` 
- **Variable:**
	- Variable_name Data_type  `:=` Initial_value  (`:=` this is the assignment operator)
	- **Data types:**
		- **Static:**
			- `INT`
			- `NUMERIC(x,y)` where x is the number of digits before the decimal and y is the number of digits after decimal point from left to right
			- `VARCHAR(x)` stores string with size x
			- `BOOLEAN`
			- `DATE` stores (year:month:day)
			- `TIMESTAMP` stores both date and time stamps 
		- **Dynamic:**
			- `%TYPE` if we have an already declared variable we could declare a new variable using it, e.g. `v_num INT`    `v_temp v_num%TYPE` 
			- `%ROWTYPE` if we have an entity containing multipe datatypes, e.g. `dept_records departments%ROWTYPE` where departments is an entity containing attributes
- **Flow Control:**
	- If conditions must include at the end `END IF`
	- For loop we say `FOR i IN x..y` where x is less than y, and `FOR i IN REVERSE y..x` where y is greater than x 
- **Procedure:**
	- **Declare:**
		- `CREATE PROCEDURE change_salary(v_emp_id IN NUMERIC)`                 `IN` is a parameter mode, which is there by default 
		- `LANGUAGE plpgsql` 
		- `AS $$` 
		- Continue the same as PL/pgSQL structure after the `$$`   
	- **Calling:**
		- `CALL change_salary(2)`                                 Must be same order
		- `CALL change_salary(v_emp_idj=>2)`        No order
	- **Remove:**
		- `DROP PROCEDURE change_salary;`
- **Function:**
	- **Declare:**
		- `CREATE FUNCTION get_sal(v_emp_id IN NUMERIC)`
		- `RETURNS NUMERIC` 
		- `LANGUAGE plpgsql`, continue same as procedure but at the end we must `RETURN V_emp_salary`, in the BEGIN scope

---
## 📘Lab 7

- **Analyzing:**
	- **Explain:**
		- It only estimates the plan without actually executing the query
		- `EXPLAIN query` 
	- **Explain analyze:**
		- Actually executes the query and shows the actual execution statistics in addition to the execution plan
		- `EXPLAIN ANALYZE query` 
- **Index:**
	- **Overview:** 
		- The problem is that queries can take too much time to execute which can't happen with sensitive DB like hospital DB
	- **Solution:** 
		- We could try and analyse data first so that we know the time it takes and try and improve it using other methods like (index scaning)
	- **Scanning Types:**
		- **Sequential:** Scans every row in the table sequentially from start to end
		- **Index:** Traverses the B-Tree to find matching pointers, then fetches table rows
	- **Creating:**
		- `CREATE INDEX index_name ON table_name (column_name);` 
		- `CREATE INDEX index_name ON table_name (department_id, hire_date);`    -->  Composite Index
	- **Removing:**
		- `DROP INDEX index_name;` 
	- **Advantages of Indexes:**
		- **Faster Searching:** Speed up queries using `WHERE`
		- **Faster JOINs:** Improve matching between tables using foreign keys
		- **Faster Sorting & Grouping:** Help with `ORDER BY` and some `GROUP BY` queries
		- **Efficient Lookups:** Especially useful for columns with many distinct values
		- **Multiple Columns:** Composite indexes can optimize queries that frequently use multiple columns together
	- **Disadvantages of Indexes:** 
		- **Slower Writes:** `INSERT`, `UPDATE`, and `DELETE` may need to update indexes
		- **Extra Storage:** Indexes consume additional disk space
		- **Maintenance Overhead:** Too many unnecessary indexes increase database maintenance and query-planning costs, resulted from deleting and inserting
		- **Index Bloat:** Frequent updates and deletes can cause indexes to use space inefficiently `REINDEX INDEX CONCURRENTLY index_name;` 
- **Pagination:**
	- **Overview:**
		- It's the technique of dividing query results into smaller sets (pages) instead of retrieving all records at once
	- **Approaches:**
		- **Offset:**
			- `SELECT id, first_name FROM employees`
			- `ORDER BY id`
			- `LIMIT 10`
			- `OFFSET 0;` this starts the counting from the first row, if offset is 10 then it skips the first 10 rows and starts from 11 
		- **Keyset:**
			- `SELECT id, first_name FROM employees`
			- `WHERE id>20`
			- `ORDER BY id`
			- `LIMIT 10;` 
		- **Note:**
			- `ORDER BY`  is mandatory 

---
## 📘Lab 8

- 