# Evolution of Todo - Phase I: Foundation

A simple console-based todo list application built with Python. Phase I provides basic CRUD operations for managing tasks in memory.

## Features

✅ Add new tasks with descriptions
✅ View all tasks with ID, description, and status
✅ Update task descriptions
✅ Delete tasks
✅ Mark tasks as complete or incomplete
✅ Clean exit with goodbye message

## Requirements

- Python 3.13+
- No external dependencies (uses Python standard library only)

## Quick Start

### Running the Application

From the repository root:

```bash
python run.py
```

Or using the module syntax:

```bash
python -m src.main
```

### Basic Usage

1. Launch the application
2. Select option 1 to add a task
3. Enter a task description
4. Select option 2 to view all tasks
5. Select option 5 to mark a task complete (enter task ID)
6. Select option 7 to exit

## Menu Options

```
=== Todo List ===
1. Add Task
2. View All Tasks
3. Update Task Description
4. Delete Task
5. Mark Task Complete
6. Mark Task Incomplete
7. Exit
```

## Example Session

```
=== Todo List ===
Enter your choice (1-7): 1
Enter task description: Buy groceries
[OK] Task added successfully with ID 1.

Enter your choice (1-7): 2
=== Your Tasks ===
[1] Buy groceries (Incomplete)

Total: 1 tasks (0 complete, 1 incomplete)

Enter your choice (1-7): 5
Enter task ID: 1
[OK] Task 1 marked as complete.

Enter your choice (1-7): 7
Goodbye! Your tasks will not be saved.
```

## Project Structure

```
Todo app/
├── src/
│   ├── domain/
│   │   └── task.py              # Task entity
│   ├── services/
│   │   └── task_service.py      # Business logic
│   ├── cli/
│   │   └── menu.py              # User interface
│   └── main.py                  # Application entry point
├── specs/
│   └── 001-phase-i-foundation/  # Feature specifications
├── run.py                       # Launcher script
└── README.md                    # This file
```

## Important Notes

- **No Persistence**: Tasks are stored in memory only and will be lost when the application exits
- **Single Session**: Each run starts with an empty task list
- **Console Only**: Text-based interface designed for terminal use

## Phase I Constraints

This is Phase I (Foundation) of the Evolution of Todo project. The following features are **intentionally excluded**:

- File persistence (coming in Phase II)
- Database storage (coming in Phase II)
- Web interface (coming in Phase II)
- User authentication (coming in Phase II)
- AI features (coming in Phase III)
- Distributed architecture (coming in Phase IV)

## Development

### Project Philosophy

This project follows **Spec-Driven Development (SDD)**:
- All features are specified before implementation
- No feature invention beyond specifications
- Clean architecture with clear layer separation
- Constitutional principles guide all development

### Architecture

**Domain Layer** (`src/domain/`)
- Pure data entities with validation
- Task entity with ID, description, and status

**Service Layer** (`src/services/`)
- Business logic and CRUD operations
- Input validation and error handling
- In-memory storage management

**CLI Layer** (`src/cli/`)
- User interaction and menu display
- Input collection and result display
- Error message presentation

## Documentation

Complete documentation available in `specs/001-phase-i-foundation/`:
- `spec.md` - Feature specification
- `plan.md` - Implementation plan
- `data-model.md` - Entity definitions
- `tasks.md` - Implementation tasks
- `quickstart.md` - Usage guide
- `contracts/cli-interface.md` - Interface contracts

## License

This project is part of the Evolution of Todo educational series demonstrating spec-driven development practices.
