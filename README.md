# Python--Mysql--notes--server
Notes server built with python and Mysql (CRUD operations)
A command-line (CLI) Notes Saver application built with *Python* (mysql-connector-python) and *MySQL* to perform full *CRUD* (Create, Read, Update, Delete) operations with persistent database storage.

## What This Project Demonstrates
- *Database Design:* Created the notes_db database and notes table with auto-increment primary keys, NOT NULL title validation, and automatic created_at and updated_at timestamps.
- *CRUD Operations:* Added, viewed, updated, and deleted notes using parameterized SQL queries (%s).
- *Error Handling & Input Validation:* Handled empty inputs, invalid IDs, and MySQL connection/query errors cleanly with try-except-finally blocks.

## File Included
- python mysql note server.txt — SQL schema/CRUD queries and menu-driven Python CRUD application.

## How to Run Locally
1. Install the connector: pip install mysql-connector-python
2. Run the SQL queries in MySQL to create notes_db and the notes table.
3. Add your local MySQL password in get_db_connection() and run the Python script.
