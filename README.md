# 💰 FinTrack Pro - CLI Finance Manager

FinTrack Pro is a Command-Line Personal Finance Management System built using **Python** and **SQLAlchemy ORM**.  
It allows users to manage expenses, categories, subscriptions, and monthly budgets using a SQLite database.

---

## 🚀 Features

- Add Expense Categories
- Add, Update, Delete Expenses
- Search Expenses by Date
- Category-wise Expense Report
- Add Subscriptions
- Set Monthly Budget
- Budget Alert System
- SQLite Database Integration
- ORM-based Database Handling (SQLAlchemy)

---

## 🛠️ Technologies Used

- Python 3
- SQLAlchemy
- SQLite
- CLI (Command Line Interface)

---

## 📂 Database Tables

The project automatically creates 4 tables:

### 1. Categories
- id (Primary Key)
- name

### 2. Expenses
- id (Primary Key)
- title
- amount
- date (YYYY-MM-DD)
- category_id (Foreign Key)

### 3. Subscriptions
- id (Primary Key)
- name
- amount
- next_date (YYYY-MM-DD)

### 4. Budgets
- id (Primary Key)
- month (YYYY-MM)
- limit

---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/fintrack-pro.git
cd fintrack-pro
```

### Step 2: Install Dependencies

```bash
pip install sqlalchemy
```

### Step 3: Run the Project

```bash
python filename.py
```

---

## 🖥️ Menu Options

When you run the program, you will see:

```
===== FINTRACK PRO =====
1. Add Category
2. Add Expense
3. Update Expense
4. Delete Expense
5. Search Expense by Date
6. Category Wise Report
7. Add Subscription
8. Set Monthly Budget
9. Budget Alert
10. Exit
```

---

## 📊 How It Works

- The program connects to a SQLite database named `fintrack.db`
- Tables are created automatically using SQLAlchemy ORM
- User interacts through CLI menu
- Data is stored and retrieved from database
- Reports are generated using SQL queries

---

## 🎯 Concepts Used

- Object Oriented Programming (OOP)
- SQLAlchemy ORM
- One-to-Many Relationship
- Foreign Keys
- CRUD Operations
- Raw SQL Queries
- Session Management

---

## 👨‍💻 Author

Newin Paul  
Python & Cyber Security Student  

---

⭐ If you like this project, consider giving it a star!
