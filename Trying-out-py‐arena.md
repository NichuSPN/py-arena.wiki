# 🎯 Example Project: Using `py-arena`

This repository demonstrates how to use the **`py-arena`** package to interact with multiple databases and APIs. It serves as a reference to showcase the capabilities of the library without focusing on a specific use case.

👉 **Repository**: [py-arena-example](https://github.com/NichuSPN/py-arena-example)

---

## 🗂️ Codebase Overview  

This example application connects to **PostgreSQL**, **SQLite**, and **MySQL** databases using `py-arena`. It performs fundamental operations such as:  
- Creating tables  
- Inserting data  
- Querying data  
- Cleaning up by dropping tables  

It also demonstrates API interactions, including simple HTTP requests with callbacks.

**Note**: The code serves as an educational reference and does not address any real-world use case.

---

## ✅ Requirements  

1. **Python 3.x**  
   Ensure Python 3 is installed on your machine.  

2. **Dependencies**  
   Install the required packages by running:  

   ```bash
   pip install -r requirements.txt
   ```

---

## 🔗 Database Connections

This project interacts with three types of databases:
1. PostgreSQL
   - Update the PostgreSQL connection details in database-test.py with your credentials.
2. SQLite
   - A local SQLite database file (py-arena-test.db) is created in the project directory.
3. MySQL
   - Modify the MySQL connection parameters in database-test.py to connect to your MySQL instance.

---

## 🚀 Usage

###🔧 Running the Database Tests

To run database operations (create table, insert data, query, drop table), execute the following command:
```bash
python database-test.py
```
**Operations Performed:**
- Creates a table named arena_test in all connected databases.
- Inserts sample data.
- Queries the table for specific data.
- Cleans up by dropping the table.
- Closes all database connections.

---

### 🌐 Running the API Tests

To explore the API handling features of py-arena, use the api-test.py script:
```bash
python api-test.py
```

**What this script does:**
- Fetches data from the Game of Thrones API.
- Demonstrates RESTful API interactions using callbacks.

---

## 📄 Summary

This example provides a clear overview of:
1. Database Operations: Seamlessly interacting with PostgreSQL, SQLite, and MySQL.
2. API Interactions: Managing HTTP requests with flexible callbacks.

Use this project as a starting point to explore py-arena and integrate it into your workflows.

---

**Next:** Move forward with trying out how py-arena works with Streamlit from [py-arena-streamlit-example](https://github.com/NichuSPN/py-arena/wiki/Trying-out-py%E2%80%90arena-with-Streamlit)
