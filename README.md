<div align="center">

# 🐬 PySql

**A MySQL desktop client built with Python and Tkinter**

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-blue?style=for-the-badge)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

PySql is a desktop application for connecting to a MySQL database, running SQL queries and viewing the results in a table. I built it while learning DBMS and SQL.

## ✨ Features

- 🔌 **Database connection:** login window for host, username, password and database, with the password masked
- ✍️ **Query editor:** multi-line editor, run with the **▶ Execute** button or `F5`
- 🧩 **Query templates:** insert a starting `SELECT`, `INSERT`, `UPDATE` or `DELETE` statement
- 📊 **Results table:** columns are created from the query result, with scrollbars and a row and column count
- 🕘 **Query history:** timestamped list for the current session; click an entry to load it again
- 📤 **CSV export:** save the displayed results to a file
- ⚠️ **Error messages:** MySQL errors appear in a dialog box, and query errors also appear in the status bar

## ⚙️ How a Query Runs

```mermaid
flowchart LR
    A[Write SQL] --> B[Execute]
    B --> C{Returns rows?}
    C -- Yes --> D[Show results table]
    C -- No --> E[Commit and show affected rows]
    B -- MySQL error --> F[Show error message]
```

Changes are committed as soon as a statement runs, without a confirmation prompt.

## 🎯 Concepts Used

| Concept | In this project |
|---------|-----------------|
| **Database connectivity** | Connection and cursor from `mysql-connector-python` |
| **SQL execution** | Running statements, fetching rows, reading column names and committing changes |
| **Object-oriented programming** | The application is organised in the `PySqlClient` class |
| **GUI and event handling** | Tkinter widgets, menus, button callbacks and key bindings |
| **File handling** | Writing results with the `csv` module |
| **Exception handling** | Catching connection, query and export errors |

## 🚀 Getting Started

### Requirements
- Python 3 with Tkinter
- A running MySQL server and an account on it
- `mysql-connector-python`

### Run

```bash
git clone https://github.com/mehta-aryan/PySql.git
cd PySql
pip install mysql-connector-python
python pysql_client.py
```

## 💻 Usage

1. Enter the connection details and click **Connect**. Host and username are filled in as `localhost` and `root`.
2. Type a query, or insert a template and edit it.
3. Press `F5` in the editor or click **▶ Execute**.
4. To save the results, click **Export to CSV** and choose a file name.

The **File**, **Edit** and **Help** menus provide export and exit, clearing the query or results, and information about the application.

## 📁 Project Structure

```
PySql/
├── pysql_client.py    # Application code
├── README.md
└── LICENSE
```

## 📝 License

This project is licensed under the [MIT License](LICENSE).

## 👨‍💻 Author

**Aryan Mehta** · [@mehta-aryan](https://github.com/mehta-aryan)
