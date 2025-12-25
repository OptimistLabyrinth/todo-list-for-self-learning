# Project 1: CLI Task Manager

## Overview

A command-line interface application to manage personal tasks with persistent JSON storage. This is the foundational project for learning backend development fundamentals.

---

## Learning Objectives

| Concept | What You'll Learn |
|---------|-------------------|
| **Variables & Data Types** | Storing task data, IDs, timestamps, status values |
| **Functions** | Modular code for add, update, delete, list operations |
| **File I/O** | Reading from and writing to JSON files |
| **Data Structures** | Arrays (task list), Objects/Maps (individual tasks) |
| **Control Flow** | Conditionals for command routing, loops for listing |
| **Argument Parsing** | Processing command-line inputs (argv) |
| **Error Handling** | Graceful failures, input validation |
| **JSON Parsing** | Serialization and deserialization |

---

## Requirements

### Functional Requirements

#### Core Commands

| Command | Description | Example |
|---------|-------------|---------|
| `add <description>` | Create a new task | `task add "Buy groceries"` |
| `add <description> --due <date>` | Create task with due date | `task add "Buy groceries" --due 2024-12-25` |
| `update <id> <description>` | Update task description | `task update 1 "Buy milk"` |
| `delete <id>` | Remove a task | `task delete 1` |
| `mark-in-progress <id>` | Set status to in-progress | `task mark-in-progress 1` |
| `mark-done <id>` | Set status to done | `task mark-done 1` |
| `list` | Show all tasks | `task list` |
| `list <status>` | Filter by status | `task list done` |
| `list --sort-by-due` | List sorted by due date | `task list --sort-by-due` |
| `search <keyword>` | Search tasks by keyword | `task search "groceries"` |

#### Task Statuses

| Status | Description |
|--------|-------------|
| `todo` | Default status for new tasks |
| `in-progress` | Task is being worked on |
| `done` | Task is completed |

### Non-Functional Requirements

| Requirement | Details |
|-------------|---------|
| **No external libraries** | Use only built-in/standard library modules |
| **Persistent storage** | Tasks survive program restarts (JSON file) |
| **Auto-create storage** | Create JSON file if it doesn't exist |
| **Unique IDs** | Each task must have a unique identifier |
| **Timestamps** | Track creation and modification times |

---

## Data Model

### Task Object

```json
{
  "id": 1,
  "description": "Buy groceries",
  "status": "todo",
  "dueDate": "2024-12-25",
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

### Storage File (tasks.json)

```json
{
  "tasks": [
    {
      "id": 1,
      "description": "Buy groceries",
      "status": "todo",
      "dueDate": "2024-01-20",
      "createdAt": "2024-01-15T10:30:00Z",
      "updatedAt": "2024-01-15T10:30:00Z"
    },
    {
      "id": 2,
      "description": "Read a book",
      "status": "in-progress",
      "dueDate": null,
      "createdAt": "2024-01-15T11:00:00Z",
      "updatedAt": "2024-01-15T14:30:00Z"
    }
  ],
  "nextId": 3
}
```

---

## Command Examples

### Adding Tasks

```bash
$ task add "Buy groceries"
Task added successfully (ID: 1)

$ task add "Read a book"
Task added successfully (ID: 2)

$ task add "Go for a walk"
Task added successfully (ID: 3)
```

### Listing Tasks

```bash
$ task list
ID  Status       Description
1   todo         Buy groceries
2   todo         Read a book
3   todo         Go for a walk

$ task list done
No tasks found with status: done

$ task list in-progress
ID  Status        Description
2   in-progress   Read a book
```

### Updating Tasks

```bash
$ task update 1 "Buy groceries and cook dinner"
Task 1 updated successfully

$ task update 99 "Something"
Error: Task with ID 99 not found
```

### Changing Status

```bash
$ task mark-in-progress 2
Task 2 marked as in-progress

$ task mark-done 1
Task 1 marked as done
```

### Deleting Tasks

```bash
$ task delete 3
Task 3 deleted successfully

$ task delete 99
Error: Task with ID 99 not found
```

### Searching Tasks

```bash
$ task search "book"
ID  Status        Description
2   in-progress   Read a book

$ task search "xyz"
No tasks found matching: xyz
```

### Adding Tasks with Due Dates

```bash
$ task add "Submit report" --due 2024-01-20
Task added successfully (ID: 4)

$ task add "Call mom"
Task added successfully (ID: 5)
```

### Listing by Due Date

```bash
$ task list --sort-by-due
ID  Status   Due Date     Description
1   todo     2024-01-20   Buy groceries
4   todo     2024-01-20   Submit report
2   in-prog  (none)       Read a book
5   todo     (none)       Call mom
```

---

## Error Handling

| Scenario | Expected Behavior |
|----------|-------------------|
| Task ID not found | Display error message, don't crash |
| Missing required argument | Display usage hint |
| Invalid command | Display available commands |
| Corrupted JSON file | Display error, suggest recovery |
| Empty description | Reject with helpful message |
| Invalid status filter | Show valid status options |
| Invalid date format | Show expected format (YYYY-MM-DD) |
| Empty search keyword | Reject with helpful message |
| No search results | Display "No tasks found matching: keyword" |

### Error Message Examples

```bash
$ task
Usage: task <command> [arguments]

Commands:
  add <description>        Add a new task
  update <id> <desc>       Update task description
  delete <id>              Delete a task
  mark-in-progress <id>    Mark task as in-progress
  mark-done <id>           Mark task as done
  list [status]            List tasks (optionally filter by status)

$ task add
Error: Description is required
Usage: task add <description>

$ task list invalid-status
Error: Invalid status 'invalid-status'
Valid statuses: todo, in-progress, done
```

---

## Implementation Phases

### Phase 1: Foundation

| Step | Task | Concepts |
|------|------|----------|
| 1.1 | Set up project structure | File organization |
| 1.2 | Parse command-line arguments | argv handling |
| 1.3 | Route commands to functions | Control flow, switch/match |
| 1.4 | Implement `add` with in-memory storage | Arrays, objects |
| 1.5 | Implement `list` (all tasks) | Loops, formatting |

### Phase 2: Persistence

| Step | Task | Concepts |
|------|------|----------|
| 2.1 | Create JSON file if not exists | File system checks |
| 2.2 | Read tasks from JSON on startup | File reading, JSON parsing |
| 2.3 | Write tasks to JSON after changes | File writing, serialization |
| 2.4 | Handle file read/write errors | Try-catch, error handling |

### Phase 3: Full CRUD

| Step | Task | Concepts |
|------|------|----------|
| 3.1 | Implement `update` | Finding by ID, mutation |
| 3.2 | Implement `delete` | Array filtering |
| 3.3 | Implement `mark-in-progress` | Status updates |
| 3.4 | Implement `mark-done` | Status updates |
| 3.5 | Implement filtered `list` | Filtering, predicates |

### Phase 4: Polish

| Step | Task | Concepts |
|------|------|----------|
| 4.1 | Add timestamps (createdAt, updatedAt) | Date handling |
| 4.2 | Improve output formatting | String formatting |
| 4.3 | Add input validation | Defensive programming |
| 4.4 | Handle edge cases | Robustness |
| 4.5 | Write README documentation | Technical writing |

---

## Stretch Goals (Optional Enhancements)

| Enhancement | What You'll Learn |
|-------------|-------------------|
| Add priority levels (low/medium/high) | Enum-like values, sorting |
| Add tags/categories | Many-to-many relationships |
| Undo last action | State management, command pattern |
| Export to CSV | Different file formats |
| Color-coded output | Terminal escape codes |
| Interactive mode | REPL pattern, input loops |

---

## Testing Checklist

### Manual Testing

- [ ] Add a task with normal description
- [ ] Add a task with spaces and special characters
- [ ] Add multiple tasks and verify IDs increment
- [ ] Add task with due date
- [ ] Add task without due date
- [ ] List all tasks
- [ ] List with each status filter
- [ ] List tasks sorted by due date
- [ ] Search for existing keyword
- [ ] Search for non-existent keyword
- [ ] Search with partial match
- [ ] Update existing task
- [ ] Update non-existent task (should error)
- [ ] Delete existing task
- [ ] Delete non-existent task (should error)
- [ ] Mark task in-progress
- [ ] Mark task done
- [ ] Restart program and verify tasks persist
- [ ] Delete tasks.json and verify it's recreated
- [ ] Run with no arguments (should show help)
- [ ] Run with invalid command (should show help)

### Edge Cases

- [ ] Empty description (should reject)
- [ ] Very long description (should handle)
- [ ] Task ID as string vs number
- [ ] Negative task ID
- [ ] Zero task ID
- [ ] Unicode characters in description
- [ ] Concurrent file access (advanced)
- [ ] Invalid date format (should reject)
- [ ] Past due date (should allow or warn)
- [ ] Search with special characters
- [ ] Case-insensitive search

---

## Project Structure (Suggested)

```
cli-task-manager/
├── README.md
├── task.js (or task.py, task.go, etc.)
└── tasks.json (auto-generated)
```

For larger implementations:

```
cli-task-manager/
├── README.md
├── src/
│   ├── main.js
│   ├── commands/
│   │   ├── add.js
│   │   ├── list.js
│   │   ├── update.js
│   │   └── delete.js
│   ├── storage/
│   │   └── json-storage.js
│   └── utils/
│       └── format.js
└── tasks.json (auto-generated)
```

---

## Success Criteria

You have completed this project when:

1. All core commands work correctly
2. Tasks persist between program runs
3. Error cases are handled gracefully
4. Code is modular and readable
5. You can explain how file I/O works
6. You can explain how JSON parsing works
7. You understand control flow and argument parsing

---

## Resources

- [Task Tracker CLI - roadmap.sh](https://roadmap.sh/projects/task-tracker)
- [Node.js File System Docs](https://nodejs.org/api/fs.html)
- [Python File I/O](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
- [Go File Handling](https://gobyexample.com/reading-files)
- [JSON Specification](https://www.json.org/)
