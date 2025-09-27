# GoIT RDB Homework 04

## 📋 Overview

This project is part of the GoIT Relational Database course, focusing on MySQL database.

## 🎯 Objectives

-   Practice database management and data manipulation
-   Work with relational data including foreign key relationships

## 🚀 Quick Start with Docker

For detailed setup instructions, including Docker container configuration, database creation, and data import procedures, please refer to the [MySQL Setup Guide](https://github.com/antmuraha/goit-rdb-hw-03/blob/main/mysql-setup.md).

### Quick Setup Summary

1. **Start MySQL Container** - Run MySQL 8 in Docker with persistent storage
2. **Copy Files** - Transfer CSV dataset and SQL scripts to container
3. **Create Database** - Execute schema creation script
4. **Import Data** - Load all CSV files into database tables
5. **Manage Container** - Start, stop, and maintain your MySQL instance

For complete step-by-step instructions with all commands, see [mysql-setup.md](https://github.com/antmuraha/goit-rdb-hw-03/blob/main/mysql-setup.md).

## Tasks

Creating a database for managing a book library.

1. DDL commands are used to create the necessary tables and their relationships.

```sql
-- Creating database
CREATE DATABASE IF NOT EXISTS LibraryManagement
    DEFAULT CHARACTER SET utf8mb4
    DEFAULT COLLATE utf8mb4_unicode_ci;

-- Using created database
USE LibraryManagement;

-- Table "authors"
CREATE TABLE authors (
    author_id INT AUTO_INCREMENT PRIMARY KEY,
    author_name VARCHAR(255)
);

-- Table "genres"
CREATE TABLE genres (
    genre_id INT AUTO_INCREMENT PRIMARY KEY,
    genre_name VARCHAR(255)
);

-- Table "books"
CREATE TABLE books (
    book_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255),
    publication_year YEAR,
    author_id INT,
    genre_id INT,
    FOREIGN KEY (author_id) REFERENCES authors(author_id),
    FOREIGN KEY (genre_id) REFERENCES genres(genre_id)
);

-- Table "users"
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100),
    email VARCHAR(255)
);

-- Table "borrowed_books"
CREATE TABLE borrowed_books (
    borrow_id INT AUTO_INCREMENT PRIMARY KEY,
    book_id INT,
    user_id INT,
    borrow_date DATE,
    return_date DATE,
    FOREIGN KEY (book_id) REFERENCES books(book_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

```

**Result:**
![Task 1 Result](images/1.1_result.jpg)
![Task 1 Result](images/1.1-2_result.jpg)

2. Filling the tables with simple fictional test data.

```sql
-- Using created database
USE LibraryManagement;

-- Insert authors
INSERT INTO authors (author_name) VALUES
('George Orwell'),
('Jane Austen');

-- Insert genres
INSERT INTO genres (genre_name) VALUES
('Dystopian'),
('Romance');

-- Insert books
INSERT INTO books (title, publication_year, author_id, genre_id) VALUES
('1984', 1949, 1, 1),   -- George Orwell, Dystopian
('Pride and Prejudice', 1901, 2, 2); -- Jane Austen, Romance

-- Insert users
INSERT INTO users (username, email) VALUES
('alice_w', 'alice@example.com'),
('bob_m', 'bob@example.com');

-- Insert borrowed_books
INSERT INTO borrowed_books (book_id, user_id, borrow_date, return_date) VALUES
(1, 1, '2025-09-01', '2025-09-15'),  -- Alice borrowed "1984"
(2, 2, '2025-09-10', NULL);          -- Bob borrowed "Pride and Prejudice", not yet returned
```

Summary of record count by tables

```sql
SELECT 'authors' AS table_name, COUNT(*) AS row_count FROM authors
UNION ALL
SELECT 'genres', COUNT(*) FROM genres
UNION ALL
SELECT 'books', COUNT(*) FROM books
UNION ALL
SELECT 'users', COUNT(*) FROM users
UNION ALL
SELECT 'borrowed_books', COUNT(*) FROM borrowed_books;
```

Clearing data and resetting primary keys of tables

```sql
SET FOREIGN_KEY_CHECKS = 0;

TRUNCATE TABLE borrowed_books;
TRUNCATE TABLE books;
TRUNCATE TABLE users;
TRUNCATE TABLE genres;
TRUNCATE TABLE authors;

SET FOREIGN_KEY_CHECKS = 1;
```

**Result:**
![Task 2 Result](images/1.2_result.jpg)

### Tasks specific on the database worked with in Homework 3 https://github.com/antmuraha/goit-rdb-hw-03/.

3. Write a query using the FROM and INNER JOIN operators that joins all the data tables (order_details, orders, customers, products, categories, employees, shippers, suppliers). To do this, you need to find the common keys.

```sql
SELECT *
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers s ON o.shipper_id  = s.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN suppliers sup ON p.supplier_id = sup.id
INNER JOIN categories cat ON p.category_id = cat.id;
```

**Result:**
![Task 3 Result](images/3_result.jpg)

4. Execute the queries listed below:

4.1. Determine how many rows you get (using the COUNT operator).

```sql
SELECT
	COUNT(*) AS total_rows
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers s ON o.shipper_id  = s.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN suppliers sup ON p.supplier_id = sup.id
INNER JOIN categories cat ON p.category_id = cat.id;
```

**Result:**
![Task 4.1 Result](images/4.1_result.jpg)

4.2. Change several INNER JOIN operators to LEFT or RIGHT JOIN. Observe what happens to the number of rows. Why? Write your explanation in a text file.

```sql
SELECT
	COUNT(*) AS total_rows

FROM order_details od
LEFT JOIN orders o ON od.order_id = o.id
LEFT JOIN customers c ON o.customer_id = c.id
LEFT JOIN employees e ON o.employee_id = e.employee_id
RIGHT JOIN shippers s ON o.shipper_id  = s.id
RIGHT JOIN products p ON od.product_id = p.id
RIGHT JOIN suppliers sup ON p.supplier_id = sup.id
INNER JOIN categories cat ON p.category_id = cat.id;
```

**Result:**
![Task 4.2 Result](images/4.2_result.jpg)

**Explanation:**
If in this query we replace several INNER JOINs with LEFT JOIN or RIGHT JOIN, in our specific case, the number of rows will not change.

When INNER JOIN is used:
Only those rows that have matching records in all joined tables are included in the result.

If we know that:

-   All tables contain matching records
-   That is, all foreign keys refer to existing rows

Then INNER JOIN, LEFT JOIN, and RIGHT JOIN will return the same number of rows.

4.3. Based on the query from item 3, select only the rows where employee_id > 3 and ≤ 10.

```sql
SELECT
	COUNT(*) AS total_rows
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers s ON o.shipper_id  = s.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN suppliers sup ON p.supplier_id = sup.id
INNER JOIN categories cat ON p.category_id = cat.id
WHERE e.employee_id > 3 AND e.employee_id <= 10;
```

**Result:**
![Task 4.3 Result](images/4.3_result.jpg)

4.4. Group by category name, count the number of rows in each group, and calculate the average quantity of products (the quantity of products is in order_details.quantity).

```sql
SELECT
	cat.name as category_name,
	COUNT(*) AS total_orders,
	AVG(od.quantity) as average_quantity
FROM order_details od
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
GROUP BY cat.name ;
```

**Result:**
![Task 4.4 Result](images/4.4_result.jpg)

4.5. Filter the rows where the average quantity of products is greater than 21.

```sql
SELECT
	cat.name as category_name,
	COUNT(*) AS total_orders,
	AVG(od.quantity) as average_quantity
FROM order_details od
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
GROUP BY cat.name
HAVING average_quantity > 21;
```

**Result:**
![Task 4.5 Result](images/4.5_result.jpg)

4.6. Sort the rows in descending order by the number of rows.

```sql
SELECT
	cat.name as category_name,
	COUNT(*) AS total_orders,
	AVG(od.quantity) as average_quantity
FROM order_details od
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
GROUP BY cat.name
HAVING average_quantity > 21
ORDER BY total_orders DESC;
```

**Result:**
![Task 4.6 Result](images/4.6_result.jpg)

4.7. Display (select) four rows, skipping the first row.

```sql
SELECT
	cat.name as category_name,
	COUNT(*) AS total_orders,
	AVG(od.quantity) as average_quantity
FROM order_details od
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
GROUP BY cat.name
HAVING average_quantity > 21
ORDER BY total_orders DESC
LIMIT 4 OFFSET 1;
```

**Result:**
![Task 4.7 Result](images/4.7_result.jpg)

## 🤝 Contributing

This is a homework project for the GoIT course. If you're also a student working on similar exercises, feel free to use this as a reference, but make sure to understand the concepts and implement your own solution.

## 📄 License

This project is created for educational purposes as part of the GoIT course curriculum.
