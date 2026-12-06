# DevOpsFlow: automatic deployment of a task API to AWS

DevOpsFlow is a small web service (a to-do list API) together with an **automatic delivery pipeline**. When someone pushes a change to the `main` branch on GitHub, the pipeline tests the code, packages it, uploads it to AWS and starts the new version, with no manual steps.

You do not need DevOps experience to read this page. Plain-language explanations of the technical terms are included.

## The two halves of the project

1. **The application** is a Java program that lets you create, list, update and delete tasks over HTTP (for example "Buy milk", status `TODO`). It lives in [`src/`](src/README.md).
2. **The delivery pipeline** is the set of files and tools that move the application from GitHub to a running server on AWS. It is defined in the [`Jenkinsfile`](Jenkinsfile) and the [`Dockerfile`](Dockerfile), and explained in [`docs/`](docs/README.md).

## What happens when code is pushed

```
GitHub (push to main)
   -> Jenkins (automation server) starts a build
   -> Maven compiles the code and runs the 22 automated tests
   -> Docker packages the application into an image
   -> Amazon ECR (private image storage) stores the image
   -> Amazon ECS on Fargate starts the new version
   -> Jenkins checks that the running API is healthy and correct
```

| Tool | What it is, in plain words |
| --- | --- |
| GitHub | Stores the code and tells Jenkins when something changes |
| Jenkins | A robot that follows the steps written in the `Jenkinsfile` |
| Maven | Builds the Java program and runs its tests |
| Docker | Packs the program and everything it needs into one portable box (an "image") |
| Amazon ECR | A private shelf in AWS where the images are kept, each labelled `build-<number>` |
| Amazon ECS with Fargate | AWS runs the box for you, so there are no servers to look after |
| IAM roles | AWS permission slips that allow Jenkins and ECS to do only what they need |

Jenkins deploys the exact image it just built, identified by its fingerprint (digest). Uploading an image to ECR by hand does **not** start a deployment.

## What is in this repository

| Path | What it holds |
| --- | --- |
| [`src/`](src/README.md) | The Java application and its automated tests |
| [`pom.xml`](pom.xml) | The Maven build file: Java 17, Spring Boot 4.1.2, dependencies |
| [`Dockerfile`](Dockerfile) | Recipe for the container image (Java 17 runtime, runs as a non-root user, port 8080) |
| [`Jenkinsfile`](Jenkinsfile) | The pipeline: checkout, build and test, Docker image, push to ECR, deploy to Fargate, verify |
| [`scripts/`](scripts/README.md) | `smoke_test.py`, the end-to-end API check run after each deployment |
| [`docs/`](docs/README.md) | Guides, the full project document with screenshots, setup scripts and AWS permission files |
| `.dockerignore`, `.gitignore`, `.gitattributes` | Keep unneeded files out of the image, out of Git, and keep line endings consistent |

## Using the API

| Method | Path | Success | Behaviour |
| --- | --- | --- | --- |
| POST | `/api/tasks` | 201 | Create a task; the ID is generated; status defaults to `TODO` |
| GET | `/api/tasks` | 200 | List all tasks sorted by ID |
| GET | `/api/tasks/{id}` | 200 | Fetch one task |
| PUT | `/api/tasks/{id}` | 200 | Replace the title, description and status |
| DELETE | `/api/tasks/{id}` | 204 | Delete a task |
| GET | `/actuator/health` | 200 | Reports whether the application is healthy |

- `title` is required and cannot be blank. `description` is optional.
- Status must be exactly `TODO`, `IN_PROGRESS` or `DONE`.
- Bad input returns 400. A missing task returns 404. Errors use the standard Problem Details JSON format.
- Tasks are kept in memory only. They are lost when the application restarts or the container is replaced.
- There is no login, database or web page.

Example, with the application running locally on port 8081:

```bash
curl -i -X POST http://127.0.0.1:8081/api/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Buy milk","description":"Two litres"}'

curl -i http://127.0.0.1:8081/api/tasks
```

## Running it on your own computer (optional)

You need Java 17, Maven and Git.

```bash
mvn -B -ntp clean verify
java -jar target/devopsflow-0.0.1-SNAPSHOT.jar --server.port=8081
```

The application listens only on localhost unless `SERVER_ADDRESS` is set. The container sets `SERVER_ADDRESS=0.0.0.0`.

## Environment used

The AWS resources were deleted after the project was completed, so nothing is running now. This repository keeps the code, pipeline and instructions so the setup can be rebuilt. The names below are the ones the project used.

- AWS region: Hyderabad (`ap-south-2`)
- ECR repository `devopsflow`, image tags `build-<Jenkins build number>`
- ECS cluster `devopsflow-cluster`, service `devopsflow-service`, task definition `devopsflow-task`, container `devopsflow`, one running task on port 8080
- Jenkins ran on an EC2 server and uses the GitHub credential ID `github-devopsflow`
- The `Jenkinsfile` contains the original account's names and IDs. To reuse the project in another AWS account, start from [`docs/project-guide/templates/`](docs/project-guide/templates/README.md) and follow [`docs/project-guide/START_HERE.md`](docs/project-guide/START_HERE.md).

## What was verified while it was running

- 22 automated tests passed.
- Jenkins builds started by GitHub pushes built the image, published it to ECR, deployed it to Fargate and passed the automatic API checks (for example build #3, task revision 12).
- A deliberately broken deployment was rolled back automatically by ECS to the previous working version.

These are observed results from the live run. Details are in the [implementation record](docs/implementation-record.md).

## Limitations

- Every push to `main`, including documentation-only changes, runs the full pipeline and replaces the running task.
- There is no load balancer, so the task's address can change after each deployment.
- The API has no authentication. Jenkins is reachable over plain HTTP on port 8080.
- If the post-deployment API check fails, the build is marked failed but the service is not rolled back automatically.
