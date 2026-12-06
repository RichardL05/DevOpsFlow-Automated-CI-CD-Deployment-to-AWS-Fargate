# src: the application and its tests

A Spring Boot (Java 17) web service for managing tasks. Spring Boot is a framework that supplies the web server and wiring, so the code only describes the task logic.

| Folder | Purpose |
| --- | --- |
| [`main/java/com/devopsflow/`](main/java/com/devopsflow/README.md) | The application code |
| [`main/resources/`](main/resources/README.md) | Application settings |
| [`test/java/com/devopsflow/`](test/java/com/devopsflow/README.md) | The 22 automated tests that run on every build |

Request flow: an HTTP request reaches `TaskController`, which asks `TaskService` to apply the rules, which stores data in `InMemoryTaskRepository`.
