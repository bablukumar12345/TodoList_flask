# To-Do List Web Application

## Overview
This project is a To-Do List Web Application developed using **Flask**. It allows users to create, **read, update, and delete tasks  (CRUD operations)** via both RESTful APIs and web templates. The application uses **SQLite** as the database for storing tasks.

The HTML templates use **Jinja2 templating engine** to dynamically render tasks and forms from the backend.

---

## Features

- Add new tasks with a **title** and **description**.
- Update existing tasks.
- Delete tasks.
- Track task **status** (pending / completed).
- RESTful API endpoints to manage tasks via **JSON requests**.
- Web interface using **HTML templates** (`index.html`, `update.html`) and **CSS styling**.
- SQLite database (`todo.db`) to store task data.
- Simple and clean user interface for easy task management.

---

## Project Structure

todo-app/
│── main.py # Flask application with API and template routes
│── README.md # Project documentation
│── instance/
│ └── todo.db # SQLite database file
│── templates/
│ ├── index.html # Main HTML page to list and add tasks
│ └── update.html # HTML page to update tasks
│── static/
│ └── style.css # CSS styling for templates
│── tests/
│ └── test_api.py # Basic pytest test


---

## Requirements
- Python 3.x
- Flask
- sqlite3 (built-in)
- Optional: pytest (for API testing)

---

## Setup and Installation

1. Clone the repository:
```bash
git clone <https://github.com/bablukumar12345/TodoList_flask>
cd todo-app

## Install required Python packages:

-pip install flask
-python main.py
-http://127.0.0.1:5000




#Notes
This application can be run locally without any hosting.

The project is fully functional using Flask, HTML templates (Jinja2), CSS, and SQLite.

API and templates are integrated, so user actions on the web interface use the same backend API.

#Author
Bablu Kumar
Email: babluk22850@gmail.com
GitHub: https://github.com/ 