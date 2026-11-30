# 📝 To-Do List Manager

A simple, interactive, and user-friendly **To-Do List Manager** built using Python. This project helps users organize their daily activities by adding, editing, deleting, searching, and tracking tasks through a command-line interface.

It also includes file-based storage, allowing tasks to remain saved even after the program is closed.

## 🚀 Features

- **Add Tasks:** Create new tasks with a title, description, and priority.
- **View Tasks:** Display all saved tasks in an organized format.
- **Mark as Completed:** Update task status when a task is finished.
- **Edit Tasks:** Modify existing task details and priorities.
- **Delete Tasks:** Remove tasks with a confirmation step.
- **Search Tasks:** Find tasks using keywords from their titles or descriptions.
- **Filter Tasks:** Separate pending and completed tasks.
- **Task Statistics:** View total, completed, and pending tasks along with the completion percentage.
- **Data Persistence:** Automatically save tasks in a local `tasks.txt` file.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Core programming language |
| pathlib | File path management |
| File Handling | Saving and loading tasks |
| Lists & Dictionaries | Managing task data |
| Functions | Organizing program logic |
| Exception Handling | Handling invalid inputs and file errors |

## 📂 Project Structure

```text
To-Do-List-Manager/
│
├── todo.py          # Main Python application
├── tasks.txt        # Stores saved tasks (created automatically)
└── README.md        # Project documentation
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Open the project folder**

```bash
cd To-Do-List-Manager
```

**3. Run the Python program**

```bash
python todo.py
```

No external Python libraries are required.

## 💻 Application Menu

```text
==========================================
           TO-DO LIST MANAGER
==========================================
1. Add a new task
2. View all tasks
3. Mark task as completed
4. Edit a task
5. Delete a task
6. Search tasks
7. Filter tasks
8. View task statistics
9. Exit
==========================================
```

## 📸 How It Works

1. Run the Python application.
2. Select an option from the menu.
3. Enter the required task information.
4. Manage your tasks using the available operations.
5. Exit the application to save your task data.

## 🎯 Learning Objectives

This project demonstrates the practical implementation of fundamental Python programming concepts:

- Functions and modular programming
- Lists and dictionaries
- Conditional statements and loops
- File handling and data persistence
- Exception handling
- List comprehensions
- String manipulation
- Basic CRUD operations (Create, Read, Update, Delete)

## 🔮 Future Improvements

- Add task deadlines and reminders.
- Implement a graphical user interface (GUI).
- Add task sorting by priority.
- Introduce user authentication.
- Store tasks using an SQLite database.

## 👨‍💻 Author

**Anish Mukherjee**

B.Tech CSE – Cybersecurity Student

GitHub: [@mukherjeeanish97-cyber](https://github.com/mukherjeeanish97-cyber)

---

⭐ If you find this project useful, feel free to explore the code and suggest improvements.

*Built with Python as a learning project.*
