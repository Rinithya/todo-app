# Java To-Do List (Console App)

A simple command-line To-Do List application written in plain Java (no external dependencies).

## Features
- Add tasks
- View all tasks
- Mark tasks as done
- Delete tasks
- Exit

## Requirements
- Java 17+ (JDK, not just JRE)

## How to Run

```bash
cd src
javac TodoApp.java
java TodoApp
```

## Example

```
=== Java To-Do List ===

1. Add task
2. View tasks
3. Mark task as done
4. Delete task
5. Exit
Choose an option: 1
Enter task description: Buy groceries
Task added.
```

## Project Structure

```
todo-app/
├── src/
│   └── TodoApp.java
└── README.md
```

## Notes
Tasks are stored in memory only — they reset when the program exits. A natural next step would be to save tasks to a file (or a database) so they persist between runs.
