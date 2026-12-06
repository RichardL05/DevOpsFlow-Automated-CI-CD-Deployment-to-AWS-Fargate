# Automated tests

These tests run on every build (`mvn clean verify`). If any fails, the pipeline stops and nothing is deployed.

| File | What it checks |
| --- | --- |
| `TaskApiIntegrationTest.java` | Starts the application and calls the real web addresses: create, list, fetch, update, delete, bad input and missing tasks |
| `task/TaskServiceTest.java` | Checks the business rules in `TaskService` on their own, without a web server |
