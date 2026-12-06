# Application code

| File or folder | What it does |
| --- | --- |
| `DevopsflowApplication.java` | The starting point. Running it starts the web server. |
| `task/` | Everything about tasks (see below) |
| `error/ApiExceptionHandler.java` | Turns problems such as invalid input or a missing task into clean 400 and 404 responses in the standard Problem Details JSON format |

## `task/`

| File | What it does |
| --- | --- |
| `TaskController.java` | Defines the web addresses under `/api/tasks` and what each one returns |
| `TaskService.java` | The rules: trims titles, defaults status to `TODO`, reports missing tasks |
| `InMemoryTaskRepository.java` | Stores tasks in the computer's memory and hands out increasing IDs. Data is lost on restart. |
| `Task.java` | One task: ID, title, description, status |
| `TaskStatus.java` | The allowed statuses: `TODO`, `IN_PROGRESS`, `DONE`. Anything else, including numbers, is rejected. |
| `CreateTaskRequest.java` | The expected body when creating a task. Title cannot be blank. |
| `UpdateTaskRequest.java` | The expected body when updating. Title and status are both required. |
| `TaskNotFoundException.java` | Raised when an ID does not exist; becomes a 404 |
