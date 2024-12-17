# **Arena**: API and Relational Engine for Network Applications 🏟️  

**Arena** is a Python package that serves as a unified **Data and API Access Layer**, simplifying interactions with various databases and APIs. It provides a clean, organized interface to streamline data access and API management.

---

## 🚀 Features  

- **Unified Database Interface**: Interact seamlessly with multiple database systems (PostgreSQL, MySQL, SQLite).  
- **Powerful API Handler**: Easily manage HTTP requests and responses with callback support.  
- **Template-Based SQL Resolution**: Write clean and reusable SQL queries with parameter templates.  
- **Callback Support**: Execute custom logic on API request success or failure.  

---

## 📚 API Reference  

### **APIHandler**  

The `APIHandler` class simplifies API interactions with built-in support for callbacks.  

- **`__init__(baseUrl, headers=None)`**  
  Initializes the APIHandler with a base URL and optional HTTP headers.  
  - `baseUrl` _(str)_: Base endpoint for the API.  
  - `headers` _(dict, optional)_: Default headers to include in all requests.  

- **`runAPI(apiConfig)`**  
  Executes an API request based on the provided configuration.  
  - `apiConfig` _(dict)_: Contains method, endpoint, and optional body/params.  

- **`runAPIWithCallbacks(apiConfig, onSuccess=None, onError=None)`**  
  Executes an API request and handles success or error scenarios with callbacks.  
  - `apiConfig` _(dict)_: API configuration.  
  - `onSuccess` _(function, optional)_: Function to execute on a successful response.  
  - `onError` _(function, optional)_: Function to execute on an error response.  

---

### **SQLDB**  

`SQLDB` is the base class for interacting with databases. Subclasses are provided for PostgreSQL, MySQL, and SQLite.  

- **`create_connection()`**  
  Creates a connection to the database. _(Implemented in subclasses)_  

- **`run_sql(query, isUpdate=False)`**  
  Executes a SQL query or command.  
  - `query` _(str)_: SQL query to execute.  
  - `isUpdate` _(bool, optional)_: Set to `True` for insert/update/delete operations.  

- **`close_connection()`**  
  Closes the database connection.  

- **`resolve_template(query, params)`**  
  Resolves a SQL query template by replacing placeholders with provided parameters.  
  - `query` _(str)_: SQL query template with placeholders.  
  - `params` _(dict)_: Key-value pairs to resolve placeholders.  

---

### **Database Classes**  

Arena includes specialized classes for each supported database:  

- **Postgres**: Handles PostgreSQL connections.  
- **MySQL**: Manages MySQL interactions.  
- **SQLite**: Manages lightweight SQLite databases.  

All classes inherit from `SQLDB` and implement the required database-specific functionality.

---

## 🛠️ Database Support  

The **arena** package supports the following databases:  

| **Database**   | **ORM/Driver**       |
|----------------|-----------------------|
| PostgreSQL     | `psycopg2`           |
| MySQL          | `mysql.connector`    |
| SQLite         | `sqlite3`            |

By default, these database classes focus on **query execution**. However, the underlying database connection is exposed through the `dialect` object, allowing you to access ORM-specific functionality directly.

---

## 📝 Summary

Arena provides a robust and flexible foundation for interacting with both databases and APIs in a Pythonic way. With features like reusable classes, callbacks, and template-based queries, it simplifies complex data workflows and keeps your code organized.

---

Start exploring Arena to streamline your API and database management today! 🚀
Next: Check out the [Setup Guide](https://github.com/NichuSPN/py-arena/wiki/Setup) to get started!