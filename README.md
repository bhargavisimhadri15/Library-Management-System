# 📚 Library Management System

A **simple SQL-based Library Management System** to manage books, members, and borrow records.
This project demonstrates **database design, SQL queries, and basic data management skills**.

---

## ✨ Features

* Add, update, and delete books and members
* Record book borrowing and returns
* View books borrowed by each member
* Track overdue books
* Count books by genre

---

## 🛠 Database Structure

### **Books**

| Column         | Type     | Description             |
| -------------- | -------- | ----------------------- |
| book_id        | INT (PK) | Unique ID for each book |
| title          | VARCHAR  | Book title              |
| author         | VARCHAR  | Author of the book      |
| published_year | YEAR     | Year of publication     |
| genre          | VARCHAR  | Book genre              |

### **Members**

| Column          | Type     | Description               |
| --------------- | -------- | ------------------------- |
| member_id       | INT (PK) | Unique ID for each member |
| name            | VARCHAR  | Member name               |
| email           | VARCHAR  | Member email              |
| membership_date | DATE     | Date of membership        |

### **BorrowRecords**

| Column      | Type     | Description                                   |
| ----------- | -------- | --------------------------------------------- |
| borrow_id   | INT (PK) | Unique ID for each borrow record              |
| book_id     | INT (FK) | ID of borrowed book (references Books)        |
| member_id   | INT (FK) | ID of borrowing member (references Members)   |
| borrow_date | DATE     | Date when book was borrowed                   |
| return_date | DATE     | Date when book was returned (NULL if pending) |

---

## 🚀 How to Run

1. Install **MySQL** and open MySQL Workbench or Command Line.
2. Create the database:

```sql
CREATE DATABASE library_db;
USE library_db;
```

3. Create tables (`Books`, `Members`, `BorrowRecords`) according to the structure above.
4. Insert sample data and run queries to test functionality:

```sql
-- Example: Add a book
INSERT INTO Books (title, author, published_year, genre) 
VALUES ('The Great Gatsby', 'F. Scott Fitzgerald', 1925, 'Classic');

-- Example: Record a borrow
INSERT INTO BorrowRecords (book_id, member_id, borrow_date, return_date) 
VALUES (1, 1, '2026-01-15', NULL);
```

5. Use SQL queries to view borrowed books, track overdue items, or count books by genre.

---

## 🎯 Learning Outcomes

* Designed relational database schema
* Practiced **SQL CRUD operations** (Create, Read, Update, Delete)
* Learned **foreign key relationships** and referential integrity
* Built queries to track borrow records and analyze data

