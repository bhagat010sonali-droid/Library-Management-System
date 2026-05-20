 📚 Library Management System

A SQL-based **Library Management System** project designed to efficiently manage books, members, borrowing records, fines, and library activities using relational database concepts and advanced SQL queries.

---

# 📌 Project Overview

This project demonstrates how SQL can be used to manage and analyze a library database in a simple and effective way.

The system helps:
- Manage books and members
- Track borrowed and returned books
- Identify overdue and pending returns
- Maintain fine records
- Analyze library activity using SQL queries

The project also showcases the use of:
- JOIN Queries
- Window Functions
- Aggregate Functions
- Subqueries
- Logical Queries

---

# 🚀 Features

## 📖 Book Management
- Store and manage book details
- Track available and borrowed books
- Identify unused books

## 👥 Member Management
- Store member information
- Track active and inactive members
- Monitor new registrations

## 🔄 Borrow & Return Tracking
- Record borrowing activity
- Track pending returns
- Identify overdue books

## 💰 Fine Management
- Store fine details
- Calculate total fines collected
- Rank members based on fines

## 📊 Data Analysis
- Most borrowed books
- Running total of fines
- Reading activity analysis
- Borrowing patterns

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|----------|
| SQL | Database Queries |
| MySQL / PostgreSQL | Database Management |
| DBMS Concepts | Relational Database Design |

---

# 🗂️ Database Schema

## 📘 Books Table

Stores all book-related information.

| Column Name | Description |
|-------------|-------------|
| Book_ID | Unique ID for each book |
| Title | Book title |
| Author | Author name |
| Category | Genre/category |
| Price | Book price |
| Availability_Status | Availability status |

---

## 👤 Members Table

Stores member details.

| Column Name | Description |
|-------------|-------------|
| Member_ID | Unique member ID |
| Member_Name | Name of member |
| Registration_Date | Date of registration |
| Contact_Details | Contact information |

---

## 🔄 Borrow Table

Stores borrowing records.

| Column Name | Description |
|-------------|-------------|
| Borrow_ID | Unique borrow ID |
| Member_ID | Borrowing member |
| Book_ID | Borrowed book |
| Borrow_Date | Borrow date |
| Due_Date | Due date |
| Return_Date | Return date |
| Status | Returned/Pending |

---

## 💸 Fine Table

Stores fine details.

| Column Name | Description |
|-------------|-------------|
| Fine_ID | Unique fine ID |
| Member_ID | Member reference |
| Fine_Amount | Fine value |
| Payment_Status | Paid/Unpaid |

---

# 🔗 SQL Concepts Used

# 1️⃣ JOIN Queries

## ✅ Show Which Member Borrowed Which Book

Uses:
```sql
INNER JOIN
```

Displays:
- Member name
- Book title
- Borrow date

### Purpose
Tracks borrowing activity.

---

## ✅ Find Members With Pending Books

Filters:
```sql
Status = 'Pending'
```

### Purpose
Identifies books not yet returned.

---

## ✅ Show Fines With Member Names

Joins:
- Fine
- Members

### Purpose
Tracks fines paid by members.

---

## ✅ List All Books Even If Not Borrowed

Uses:
```sql
LEFT JOIN
```

### Purpose
Identifies unused books.

---

## ✅ Count Books Borrowed Per Member

Uses:
```sql
COUNT()
GROUP BY
```

### Purpose
Shows reading activity.

---

# 2️⃣ Window Functions

## ✅ Rank Books By Price

Uses:
```sql
RANK()
```

### Purpose
Ranks books by highest price.

---

## ✅ Row Number For Each Borrow Record

Uses:
```sql
ROW_NUMBER()
```

### Purpose
Assigns sequential numbers.

---

## ✅ Running Total Of Fines

Uses:
```sql
SUM() OVER()
```

### Purpose
Calculates cumulative fine collection.

---

## ✅ Dense Rank Members By Fine

Uses:
```sql
DENSE_RANK()
```

### Purpose
Ranks members without skipping numbers.

---

## ✅ Next Borrow Date

Uses:
```sql
LEAD()
```

### Purpose
Analyzes borrowing patterns.

---

# 3️⃣ Subqueries

## ✅ Find Most Expensive Book

Uses:
```sql
MAX()
```

### Purpose
Finds highest-priced book.

---

## ✅ Members Who Borrowed Books

Uses:
```sql
IN
```

### Purpose
Shows active members.

---

## ✅ Books Never Borrowed

Uses:
```sql
NOT IN
```

### Purpose
Identifies unused inventory.

---

## ✅ Members With Highest Fine

Uses nested query.

### Purpose
Finds members with highest penalties.

---

## ✅ Members Who Never Borrowed

### Purpose
Identifies inactive members.

---

## ✅ Overdue Books

Checks:
- Pending status
- Due dates

### Purpose
Tracks overdue returns.

---

# 🎯 Additional Logic Queries

## 📚 Top Borrowed Books
Finds the most popular books.

---

## 👥 Members Registered After March 20
Tracks newly joined members.

---

## ⏰ Books Returned On Time
Identifies punctual members.

---

## 🆕 Recently Added Books
Displays latest books added.

---

## 💰 Total Fine Collected
Calculates total fine revenue.

---

# 📈 Advantages Of The System

- Reduces manual work
- Improves record accuracy
- Fast data retrieval
- Better organization
- Easy report generation
- Efficient tracking system

---

# 📚 Learning Outcomes

This project helps in understanding:
- Relational Database Design
- SQL Query Writing
- Data Analysis Using SQL
- Window Functions
- Subqueries
- Aggregate Functions
- Real-world DBMS Applications

---

# 📸 Project Screenshots

Add screenshots here:

```md
/assets/schema.png
/assets/queries.png
/assets/output.png
```

---

# ▶️ How To Run The Project

## Step 1: Create Database
```sql
CREATE DATABASE LibraryManagementSystem;
```

---

## Step 2: Create Tables
Run all schema creation queries for:
- Books
- Members
- Borrow
- Fine

---

## Step 3: Insert Sample Data
Insert sample records into tables.

---

## Step 4: Execute Queries
Run JOIN, Window Function, and Subquery examples.

---

# 📂 Project Structure

```bash
Library-Management-System/
│
├── README.md
├── schema.sql
├── queries.sql
├── sample_data.sql
├── screenshots/
└── assets/
```

---

# 📌 Future Enhancements

- GUI Integration
- Login Authentication
- Book Reservation System
- Automated Fine Calculation
- Dashboard & Reports
- Web-Based Application

---

# 📌 Conclusion

The **Library Management System** project demonstrates how SQL can efficiently manage library operations using relational databases and advanced queries.

The project simplifies:
- Book management
- Member tracking
- Fine calculation
- Borrow/return monitoring
- Data analysis

It is a practical implementation of DBMS concepts for real-world library operations.

---

# 👨‍💻 Author

**Sonali Bhagat**

ASpiring Data Analyst |SQL|PowerBi|Python
