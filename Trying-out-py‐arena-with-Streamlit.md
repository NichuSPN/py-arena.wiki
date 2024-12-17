# 🌐 COVID Data Dashboard with `py-arena` and Streamlit  

👉 **Repository**: [py-arena-streamlit-example](https://github.com/NichuSPN/py-arena-streamlit-example)

This project demonstrates how to use **`py-arena`** to build a COVID-19 data dashboard using **Streamlit**. The dashboard interacts with both **APIs** and a **PostgreSQL database** to fetch and visualize data, showcasing the unified interface provided by `py-arena` for API and database access.

---

## 🎯 Why `py-arena`?  

`py-arena` simplifies working with multiple data sources—**APIs** and **databases**—in a Python application. For this project:  
1. **APIs**: Fetch COVID-19 metrics via a RESTful API using `APIHandler`.  
2. **Databases**: Store and query COVID-19 historical data from a **PostgreSQL** database using `SQLDB` classes.  

This example highlights how `py-arena` enables clean, organized, and reusable code for managing data pipelines in your projects.  

---

## 🚀 Features  

- **Unified Data Access**: Use `py-arena` to interact seamlessly with APIs and databases in the same project.  
- **Historical Data Visualization**: Fetch and display trends for metrics like hospitalized cases, deaths, and positives.  
- **Date-Specific Queries**: Select a date and retrieve COVID-19 statistics using SQL templates.  
- **Interactive UI**: Built with **Streamlit** for quick dashboard development.  

---

## 🛠️ Key Components  

### 🔗 API Integration  
The **COVID Tracking Project API** is accessed using the `APIHandler` class:  
```python
from arena.api_handler import APIHandler  

api = APIHandler(baseUrl="https://covidtracking.com")  

response = api.runAPI({
    "endpoint": "/api/v1/us/daily.json",
    "method": "GET"
})
```

### 🗄️ Database Integration

COVID-19 historical data is stored and queried using SQLDB classes from py-arena:
```python
from arena.databases.postgres import Postgres  

db = Postgres({"database": "covid_db", "user": "username", "password": "password"})  

# Query data
success, data = db.run_query("SELECT * FROM corona_history_values WHERE date = {{date}}", params={"date": "20200501"})
print(success, data)

db.close_connection()
```

---

## 💻 Setting Up the Dashboard

Follow these steps to set up the PostgreSQL database and run the Streamlit dashboard:

**1️⃣ Database Setup**
1. **Install PostgreSQL:** Download it from [here](https://www.postgresql.org/download/). Login through Command line
2. **Create a Database:**
    ```sql
    create database covid_db;
    ```
3. **Import Data:** Run the provided script.sql file to set up the table and data:
    ```sql
    \i path/to/project/sql/script.sql
    ```
4. **Verify Data:**
    ```
    SELECT * FROM corona_history_values LIMIT 10;
    ```
**2️⃣ Project Installation**
1. **Clone the Repository**
    ```bash
    git clone https://github.com/NichuSPN/py-arena-streamlit-example.git
    cd py-arena-streamlit-example
    ```
2. **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3. **Run the Dashboard:**
    ```bash
    streamlit run Home.py
    ```
4. **Access the Application:** Open the browser at `http://localhost:8501`

---

## 📊 Demonstrated py-arena Features
- **APIHandler:** Unified interface for API calls with support for callbacks.
- **SQLDB Classes:** Clean and reusable database connections for PostgreSQL.
- **Template Resolution:** Use parameterized queries to interact securely with your database.

---

## 📈 Explore the Example
- **Historical Data:** View trends over time using charts.
- **Custom Queries:** Use py-arena to fetch specific data from APIs or the database.
- **Streamlit UI:** Modify the dashboard easily to suit your needs.

---

## 🔗 Learn More
- [py-arena Documentation](https://github.com/NichuSPN/py-arena/wiki/link-to-your-documentation)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [COVID Tracking Project API](https://covidtracking.com/data/api)

---

This example project is designed to help you integrate py-arena into your Streamlit applications effortlessly, allowing you to manage multiple data sources without hassle. 🚀