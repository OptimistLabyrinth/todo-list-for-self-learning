# Project 1: CLI Task Manager - Deep Understanding

## What Is This Project?

A **command-line application** to manage personal tasks with **persistent JSON storage**. Think of it as a simplified version of tools like Todoist or Things, but running entirely in your terminal.

---

## Why Start Here?

This project is the **foundation** for backend development because it teaches:

| Skill | Why It Matters |
|-------|----------------|
| File I/O | Every backend reads/writes data |
| JSON | Universal data format for APIs |
| Argument Parsing | How CLIs and servers process input |
| CRUD Operations | Core of all applications (Create, Read, Update, Delete) |
| Error Handling | Production code must handle failures gracefully |

---

## Learning Objectives Breakdown

### 1. Variables & Data Types
You'll store task data like:
- `id` (number)
- `description` (string)
- `status` (string: "todo", "in-progress", "done")
- `dueDate` (string or null)
- `createdAt`, `updatedAt` (timestamps)

### 2. Functions
Modular code for each operation:
```
addTask(description, dueDate)
updateTask(id, newDescription)
deleteTask(id)
listTasks(filter)
markStatus(id, status)
searchTasks(keyword)
```

### 3. File I/O
- Read tasks from `tasks.json` on startup
- Write tasks to `tasks.json` after every change
- Create the file if it doesn't exist

### 4. Data Structures
- **Array**: Store list of tasks
- **Object/Map**: Each individual task with properties

### 5. Control Flow
- **Conditionals**: Route commands (`if command == "add"`)
- **Loops**: Iterate through tasks for listing/filtering

### 6. Argument Parsing
Process inputs like:
```bash
task add "Buy groceries" --due 2024-12-25
```
Extract: command=`add`, description=`"Buy groceries"`, due=`2024-12-25`

---

## Core Commands to Implement

| Command | What It Does | Example |
|---------|--------------|---------|
| `add` | Create new task | `task add "Buy milk"` |
| `add --due` | Create with due date | `task add "Report" --due 2024-12-25` |
| `update` | Change description | `task update 1 "Buy almond milk"` |
| `delete` | Remove task | `task delete 1` |
| `mark-in-progress` | Change status | `task mark-in-progress 1` |
| `mark-done` | Complete task | `task mark-done 1` |
| `list` | Show all tasks | `task list` |
| `list <status>` | Filter by status | `task list done` |
| `list --sort-by-due` | Sort by due date | `task list --sort-by-due` |
| `search` | Find by keyword | `task search "groceries"` |

---

## Data Model

### Single Task Object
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

### Storage File Structure (tasks.json)
```json
{
  "tasks": [
    { "id": 1, "description": "...", "status": "todo", ... },
    { "id": 2, "description": "...", "status": "in-progress", ... }
  ],
  "nextId": 3
}
```

**Key insight**: `nextId` ensures unique IDs even after deletions. If you delete task 2, the next task is still ID 3, not 2.

---

## Implementation Phases

### Phase 1: Foundation (Get it Working)
| Step | What to Do |
|------|------------|
| 1.1 | Set up project structure (single file is fine) |
| 1.2 | Parse command-line arguments (argv) |
| 1.3 | Route commands to handler functions |
| 1.4 | Implement `add` with in-memory storage (no file yet) |
| 1.5 | Implement `list` to display all tasks |

### Phase 2: Persistence (Make it Last)
| Step | What to Do |
|------|------------|
| 2.1 | Create JSON file if it doesn't exist |
| 2.2 | Read tasks from JSON on startup |
| 2.3 | Write tasks to JSON after changes |
| 2.4 | Handle file read/write errors |

### Phase 3: Full CRUD
| Step | What to Do |
|------|------------|
| 3.1 | Implement `update` (find by ID, change description) |
| 3.2 | Implement `delete` (filter out by ID) |
| 3.3 | Implement `mark-in-progress` |
| 3.4 | Implement `mark-done` |
| 3.5 | Implement filtered `list` (by status) |

### Phase 4: Polish
| Step | What to Do |
|------|------------|
| 4.1 | Add timestamps (createdAt, updatedAt) |
| 4.2 | Improve output formatting (aligned columns) |
| 4.3 | Add input validation |
| 4.4 | Add due dates and sorting |
| 4.5 | Add search functionality |

---

## Error Handling Scenarios

| Scenario | Expected Behavior |
|----------|-------------------|
| Task ID not found | "Error: Task with ID 99 not found" |
| Missing required argument | "Error: Description is required" |
| Invalid command | Show usage/help text |
| Corrupted JSON file | "Error: Could not parse tasks.json" |
| Empty description | "Error: Description cannot be empty" |
| Invalid date format | "Error: Use YYYY-MM-DD format" |

---

## Key Concepts to Understand

### 1. Why JSON for Storage?
- Human-readable (you can open and inspect it)
- Native to most languages (easy parsing)
- Hierarchical (good for nested data)
- Universal (APIs use it everywhere)

### 2. Why Unique IDs Matter
If you use array index as ID:
```
tasks = [task0, task1, task2]
delete task1
tasks = [task0, task2]  ← task2 is now at index 1!
```
With unique IDs, task2 remains task2 regardless of position.

### 3. Why Timestamps?
- `createdAt`: When was this task created?
- `updatedAt`: When was it last modified?
- Useful for sorting, auditing, debugging

### 4. Why Status Instead of Boolean?
Instead of `isDone: true/false`, use status string:
- Allows more states: "todo", "in-progress", "done", "blocked"
- Easier to extend later
- More descriptive in output

---

## Testing Checklist Highlights

### Must Work
- [ ] Add task with normal description
- [ ] Add task with spaces and special characters
- [ ] Multiple tasks get incrementing IDs
- [ ] List shows all tasks
- [ ] Update changes description
- [ ] Delete removes task
- [ ] Status changes work
- [ ] Tasks persist after restart
- [ ] Search finds matching tasks

### Edge Cases to Handle
- [ ] Empty description → reject
- [ ] Very long description → handle gracefully
- [ ] Negative task ID → error
- [ ] Unicode characters → should work
- [ ] Delete non-existent ID → error message
- [ ] Invalid date format → helpful error

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Using array index as ID | Use auto-incrementing counter |
| Forgetting to save after changes | Save immediately after every mutation |
| Not creating file on first run | Check if file exists, create if not |
| Case-sensitive search | Convert both to lowercase before comparing |
| Crashing on missing file | Handle gracefully, create empty structure |

---

## Q&A Session

### Question 1: Why `nextId` instead of `max(id) + 1`?

**Answer**: Main reason is **ID reuse after deletion**.

Example:
```
Tasks: [id:1, id:2, id:3]
Delete task 3
Tasks: [id:1, id:2]
max(id) + 1 = 3  ← ID 3 gets reused!
```

This causes:
- **Data confusion**: Old references to "task 3" now point to a different task
- **Log/history corruption**: "User completed task 3" - which task 3?

`nextId` is a **monotonically increasing counter** - it only goes up, never reuses values.

---

### Question 2: Two users adding tasks simultaneously?

**Answer**: Race condition - two different tasks with same ID could be created.

**Prevention strategies**:

| Strategy | How It Works | Level |
|----------|--------------|-------|
| **File locking** | Lock file during read-modify-write | Simple |
| **Atomic writes** | Write to temp file, then rename | Medium |
| **Database** | Let DB handle concurrency (transactions) | Production |
| **Optimistic locking** | Check version before saving, retry if changed | Advanced |

---

### Question 3: Why ISO 8601 date strings?

**Answer**: Multiple reasons:

| Reason | Explanation |
|--------|-------------|
| **Human readable** | `2024-01-15T10:30:00Z` vs `1705316200000` |
| **Sortable as strings** | "2024-01-15" < "2024-02-01" works with string comparison |
| **Timezone explicit** | `Z` means UTC, no ambiguity |
| **Universal standard** | ISO 8601 works across all languages/systems |
| **JSON native** | Timestamps need conversion; strings don't |

---

### Question 4: How to implement undo?

**Answer**: Use the **Command Pattern** with an action stack.

```
Stack: [
  { action: "add", taskId: 3, data: {...} },
  { action: "delete", taskId: 2, data: {...} },
  { action: "update", taskId: 1, oldData: {...}, newData: {...} }
]
```

| Action | Undo Operation |
|--------|----------------|
| `add` | Delete the added task |
| `delete` | Re-add with saved data |
| `update` | Restore `oldData` |

**Bonus consideration**: Limit stack size (e.g., last 10 actions) to prevent unbounded memory growth.
