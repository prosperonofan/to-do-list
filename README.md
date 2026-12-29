# to-do list application

A lightweight command-line To-Do List application built with Python. It provides a simple interactive interface for managing everyday tasks.

## Features

- Add new tasks.
- View existing tasks.
- Mark tasks as completed.
- Delete tasks.
- Simple menu-driven interface.

## Requirements

- Python 3.x
- No third-party libraries required.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/prosperonofan/To-Do-List.git
```

### 2. Navigate into the project directory

```bash
cd To-Do-List
```

### 3. Run the application

```bash
python to_do_list.py
```

## How It Works

When launched, the application displays a menu that allows users to select an operation:

1. Add a task.
2. View tasks.
3. Mark a task as completed.
4. Delete a task.
5. Exit the application.

## Screenshots

### Screenshot 1
![To-Do List](screenshot/to-do-list.png)

### Screenshot 2
![To-Do List](screenshot/to-do-list-1.png)

### Screenshot 3
![To-Do List](screenshot/to-do-list-2.png)

## Data Storage

The application uses JSON-based file storage to preserve tasks between sessions.

- Tasks are automatically loaded from `tasks.json` when the application starts.
- Changes made to the task list are saved to the JSON file.
- The `tasks.json` file is created automatically when tasks are first saved.

This allows users to close and restart the application without losing their saved tasks.
## Author

Onofan Prosper Ude
