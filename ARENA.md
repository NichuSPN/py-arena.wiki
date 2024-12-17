**Arena** is an API and Relational Engine for Network Applications. This package serves as a data and API access layer, providing a unified interface for interacting with various database systems and APIs.

## Features

- Unified API for interacting with multiple database systems (PostgreSQL, MySQL, SQLite).
- Easy-to-use API handler for making HTTP requests.
- Template-based SQL query resolution.
- Support for callback functions on API requests.

## API Reference

### APIHandler

- **`__init__(baseUrl, headers=None)`**: Initializes the APIHandler with a base URL and optional headers.
- **`runAPI(apiConfig)`**: Executes an API request based on the provided configuration.
- **`runAPIWithCallbacks(apiConfig, onSuccess=None, onError=None)`**: Executes an API request and handles success and error callbacks.

### SQLDB (Base Class for Databases)

- **`create_connection()`**: Creates a connection to the database. Implementation needed in subclasses.
- **`run_sql(query, isUpdate=False)`**: Executes a SQL command on the database. Implementation needed in subclasses.
- **`close_connection()`**: Closes the database connection. Implementation needed in subclasses.
- **`resolve_template(query, params)`**: Resolves a SQL query template with parameters.

### Database Classes

- **Postgres**: Interacts with PostgreSQL databases.
- **MySQL**: Interacts with MySQL databases.
- **SQLite**: Interacts with SQLite databases.

## Database Support

The `arena` package currently supports the following databases:

- PostgreSQL
- MySQL
- SQLite

These dialects use the respective orms but support only querying by default, you can find the connection in the dialect object which you can use to access the ORM as intended. Here is the dialect to ORM mapping

- PostgreSQL - `psycopg2`
- MySQL - `mysql.connector`
- SQLite - `sqlite3`
