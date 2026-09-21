# 📝 Todo Web App

A simple and lightweight **To-Do web application built with Python and Streamlit**. The application allows users to add daily tasks, view their pending tasks, and mark tasks as completed through an intuitive web interface.

The application uses a text file (`todos.txt`) for persistent task storage.

## 🚀 Live Demo

**Streamlit App:**
https://ashwin16052002-todo-web-app-web-pf8r8l.streamlit.app/

## ✨ Features

* ➕ Add new To-Do tasks
* 📋 Display all pending tasks
* ✅ Mark tasks as completed
* 💾 Store tasks persistently in `todos.txt`
* 🔄 Automatically refresh the application after completing a task
* 🌐 Simple and responsive Streamlit web interface

## 🛠️ Technologies Used

* **Python**
* **Streamlit**
* **File Handling**
* **Text File Storage**

## 📂 Project Structure

```text
Todo_web_app/
│
├── web.py
├── functions.py
├── todos.txt
├── requirements.txt
├── .gitignore
└── README.md
```

## 📌 Project Files

### `web.py`

The main Streamlit application.

It is responsible for:

* Displaying the Todo App interface
* Showing existing tasks as checkboxes
* Adding new tasks
* Removing completed tasks
* Refreshing the application after completing a task

The application uses Streamlit's `session_state` to handle new task input and checkbox interactions.

### `functions.py`

Contains the functions used for reading and writing tasks.

```python
FILEPATH = "todos.txt"
```

The application provides two main functions:

* `get_todo()` – Reads tasks from `todos.txt`
* `write_todos()` – Writes the updated task list back to `todos.txt`

### `todos.txt`

A text file used to persist the application's To-Do items.

Each task is stored as a separate line.

### `requirements.txt`

Contains the Python dependencies required to run the application.

## ⚙️ How It Works

```text
              ┌──────────────────┐
              │   Streamlit UI   │
              │     web.py       │
              └────────┬─────────┘
                       │
             Add / Complete Task
                       │
                       ▼
              ┌──────────────────┐
              │   functions.py   │
              │                  │
              │ get_todo()       │
              │ write_todos()    │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │    todos.txt     │
              │  Task Storage    │
              └──────────────────┘
```

1. The application starts by reading existing tasks from `todos.txt`.
2. Tasks are displayed as checkboxes in the Streamlit interface.
3. A user can enter a new task using the input field.
4. The task is added to the existing task list.
5. The updated list is written back to `todos.txt`.
6. When a checkbox is selected, the corresponding task is removed from the list.
7. The application reruns to display the updated task list.

## 💻 Installation

### 1. Clone the repository

```bash
git clone https://github.com/Ashwin16052002/Todo_web_app.git
```

### 2. Navigate to the project

```bash
cd Todo_web_app
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run web.py
```

The application will open in your default browser.

## 🖥️ Usage

### Add a Task

Enter your task in:

```text
Add a new todo...
```

and press Enter.

### Complete a Task

Click the checkbox next to a task. The selected task will be removed from the pending task list.

## 🎯 Learning Outcomes

This project demonstrates practical usage of:

* Python functions
* Reading and writing text files
* Streamlit application development
* Streamlit session state
* Event-driven callbacks
* Basic CRUD-style task handling
* Building a simple web interface with Python

## 🔮 Future Improvements

Possible improvements include:

* [ ] Edit existing tasks
* [ ] Add task priorities
* [ ] Add due dates
* [ ] Add task categories
* [ ] Use SQLite or PostgreSQL instead of a text file
* [ ] Add user authentication
* [ ] Add task search and filtering
* [ ] Add completed-task history

## 👨‍💻 Author

**Ashwin V**

* GitHub: https://github.com/Ashwin16052002
* LinkedIn: https://www.linkedin.com/in/ashwin-v-5124992a9/

## 📄 License

This project is intended for educational and personal use.
