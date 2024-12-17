# Welcome to **py-arena** 🏟️

Hello!

Here is the story of how this project came to life. I was exploring different frontend frameworks in Python — starting with **Django**, **Flask**, and finally landing on **Streamlit**.  

I was impressed by **Streamlit's** ability to build frontends without requiring any knowledge of **HTML** or **CSS**. Instead, everything is done using **Python**. Although the customization level cannot compare with Django or Flask, Streamlit shines when building **fast Metric Dashboards** or simple tools that need to be developed quickly.

---

## The Problem That Led to py-arena  
While **Streamlit** worked perfectly for my use case, I faced a growing challenge:  

> My project required integrating **multiple APIs** and **database sources** to display data in Streamlit.

In no time, this became unmanageable. Maintaining raw API calls and database connections cluttered my code. So, I thought:  

- Why not **organize database connections** into reusable classes?  
- Why not have **API classes** that can run with callbacks?  

Thus, **py-arena** was born. It leverages:  
- **psycopg2**, **sqlite3**, and **mysql.connector** for handling databases.  
- The **requests** library for handling API calls.

---

## About Streamlit

[Streamlit](https://streamlit.io) is an open-source Python framework for building data-driven frontends and dashboards quickly. It allows developers to build interactive applications entirely with Python.  
- 🚀 **Best for**: Rapid Metric Dashboards and simple Python-based tools.  
- 🔗 **Docs**: [Streamlit Documentation](https://docs.streamlit.io)

---

## Tools and Libraries Used

Here’s a quick introduction to the libraries that made **py-arena** possible, along with references to explore them further:

### 1. **requests**  
[requests](https://pypi.org/project/requests/) is a simple yet powerful library for making HTTP requests in Python. It simplifies interacting with APIs.  
- 🚀 **Best for**: Handling REST API calls.  
- 🔗 **Docs**: [Requests Documentation](https://requests.readthedocs.io/en/latest/)

### 2. **psycopg2**  
[psycopg2](https://pypi.org/project/psycopg2/) is the most popular PostgreSQL database adapter for Python. It enables efficient and secure interaction with PostgreSQL databases.  
- 🚀 **Best for**: Connecting and querying PostgreSQL databases.  
- 🔗 **Docs**: [psycopg2 Documentation](https://www.psycopg.org/docs/)

### 3. **sqlite3**  
[sqlite3](https://docs.python.org/3/library/sqlite3.html) is a built-in Python module for interacting with SQLite, a lightweight, file-based database.  
- 🚀 **Best for**: Small, local databases that require no configuration.  
- 🔗 **Docs**: [sqlite3 Module Documentation](https://docs.python.org/3/library/sqlite3.html)

### 4. **mysql.connector**  
[mysql-connector-python](https://pypi.org/project/mysql-connector-python/) is an official MySQL database driver for Python. It enables easy interaction with MySQL databases.  
- 🚀 **Best for**: Connecting and querying MySQL databases.  
- 🔗 **Docs**: [MySQL Connector Documentation](https://dev.mysql.com/doc/connector-python/en/)

---

## What to Expect from py-arena?  
**py-arena** is designed to simplify API and database interactions in Streamlit and other Python-based projects. With reusable classes for:  
- **APIs**: Easily manage endpoints and callbacks.  
- **Databases**: Seamlessly connect to PostgreSQL, SQLite, and MySQL.

Stay tuned for further updates, and feel free to explore the code and contribute! 🎉

---

### Get Started 🚀  
To begin, check out [ARENA - Getting Started](https://github.com/NichuSPN/py-arena/wiki/ARENA) and explore the project in action.

Happy Coding with Python 🐍 