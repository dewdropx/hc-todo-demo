# Node.js CLI Task Manager

A simple command-line task manager built using **Node.js**. This project allows users to add, list, and remove tasks directly from the terminal, with tasks stored locally in a JSON file.

## Features

- **Add Tasks:** Add new tasks through the command line.
- **List Tasks:** Display all saved tasks with their respective numbers.
- **Remove Tasks:** Delete tasks using their task number.
- **Persistent Storage:** Store tasks in a local `tasks.json` file using Node.js File System (`fs`) module.

## Tech Stack

- **JavaScript**
- **Node.js**
- **File System (`fs`) Module**
- **JSON** for local data storage

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dewdropx/hc-todo-demo.git
```

### 2. Navigate to the project directory

```bash
cd hc-todo-demo
```

### 3. Run the application

No external dependencies are required. Make sure Node.js is installed.

## Usage

### Add a task

```bash
node todo.js add "Learn Node.js"
```

### List all tasks

```bash
node todo.js list
```

Example output:

```text
1 - Learn Node.js
2 - Build a project
3 - Practice JavaScript
```

### Remove a task

```bash
node todo.js remove 2
```

This removes the task corresponding to number 2.

---

**Note:** This is a learning project built while exploring Node.js and backend development.
