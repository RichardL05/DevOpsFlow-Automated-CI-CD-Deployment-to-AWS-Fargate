# iam: the two AWS roles, explained

## In plain words

AWS keeps a strict list of who is allowed to do what. Think of a building with staff badges. A badge opens only certain doors. This project uses two badges, which AWS calls **roles**:

| Badge (role) | Who wears it | What its doors allow |
| --- | --- | --- |
| `devopsflow-ec2-role` | The build server (it runs Jenkins, the robot that builds and ships the app) | Put the packaged app into the storage shelf (Amazon ECR) and tell the runner service (Amazon ECS) to start the new version |
| `devopsflow-ecs-execution-role` | AWS's container runner (ECS Fargate) | Take the packaged app from the shelf, start it, and write its logbook |

The app itself wears no badge, because it never talks to AWS.

Each badge is described by a few small files in this folder. You can create the roles in the AWS console by following the steps below.

## Words used on this page

| Term | Plain meaning |
| --- | --- |
| Role | A set of permissions that a machine or service can put on, like a badge |
| Policy | The written list of what a role may or may not do |
| Trust policy | The rule about who is allowed to wear the role |
| Permission policy | The rule about what the wearer may do |
| Inline policy | A permission policy that lives inside one role only |
| Action | One specific thing a role may do, for example "upload an image" |
| Resource | The thing the action applies to, for example "only the `devopsflow` image repository" |
| ARN | The full address of one thing in AWS |
| Image | The packaged app, ready to run anywhere |
| Digest | A fingerprint of the exact contents of an image |
| ECR | AWS's private shelf for images |
| ECS and Fargate | AWS's service that runs your image for you, with no servers to look after |
| Task definition | The recipe for running the app: which image, how much memory, which port |
| Temporary credentials | A password that AWS hands out for a few hours and then replaces |

## The files and how to create the roles

IAM is the part of AWS that decides who may do what. Each role has its own folder. Every `.json` file in it is a complete, ready-to-paste document for the AWS console. Before pasting, replace `YOUR_ACCOUNT_ID` with your 12-digit AWS account number and `YOUR_REGION` with your region code (for example `ap-south-2`).

The files are numbered in the order to use them: the trust policy first, then the permission policies.

| Role | Worn by | What it is for |
| --- | --- | --- |
| `devopsflow-ec2-role` | The Jenkins server (EC2) | Lets Jenkins push images to ECR and deploy to ECS |
| `devopsflow-ecs-execution-role` | ECS Fargate | Lets ECS pull the image from ECR and write the container's logs |

No AWS access keys are stored anywhere. The Jenkins server receives temporary credentials from its role automatically.

## Role 1: devopsflow-ec2-role (the Jenkins server)

Files in [`devopsflow-ec2-role/`](devopsflow-ec2-role):

| File | Type | What it allows | Used in the pipeline stage |
| --- | --- | --- | --- |
| `1-trust-policy.json` | Trust | EC2 machines (`ec2.amazonaws.com`) may wear the role | n/a |
| `2-ecr-push-pull.json` | Permission | Log in to ECR, and push, pull and describe images in the `devopsflow` repository only | Push to Amazon ECR |
| `3-ecs-deployment.json` | Permission | Register and read task definitions, describe and update the one service `devopsflow-service`, and hand the execution role to ECS (`iam:PassRole`) | Deploy to ECS Fargate |
| `4-ecs-task-discovery.json` | Permission | List and describe tasks in `devopsflow-cluster` only, to find the new task's private IP | Deploy and the health check |

How to create it in the AWS console:
1. IAM, Roles, Create role. Trusted entity type: AWS service. Use case: EC2. Choose Next, attach no managed policies, name the role `devopsflow-ec2-role`, and create it.
2. Open the role, then the Trust relationships tab, Edit trust policy. Paste the whole content of `1-trust-policy.json`. (This matches what step 1 created.)
3. Permissions tab, Add permissions, Create inline policy, JSON tab. Paste `2-ecr-push-pull.json`, name it `ecr-push-pull`, and save. Repeat for `3-ecs-deployment.json` (name `ecs-deployment`) and `4-ecs-task-discovery.json` (name `ecs-task-discovery`).
4. Attach the role to the Jenkins server: EC2, select the instance, Actions, Security, Modify IAM role.
5. Check it on the server with `bash docs/project-guide/setup/08-verify-aws-role.sh`. The returned ARN must contain `assumed-role/devopsflow-ec2-role`.

## Role 2: devopsflow-ecs-execution-role (ECS Fargate)

Files in [`devopsflow-ecs-execution-role/`](devopsflow-ecs-execution-role):

| Item | Type | What it allows |
| --- | --- | --- |
| `1-trust-policy.json` | Trust | ECS tasks (`ecs-tasks.amazonaws.com`) may wear the role |
| `AmazonECSTaskExecutionRolePolicy` (AWS-managed, not in this repo) | Permission | Pull images from ECR and write logs to CloudWatch (`/ecs/devopsflow`) |

How to create it in the AWS console:
1. IAM, Roles, Create role. Trusted entity type: AWS service. Use case: Elastic Container Service, then "Elastic Container Service Task". This sets the same trust as `1-trust-policy.json`.
2. On the permissions page, search for and attach `AmazonECSTaskExecutionRolePolicy`.
3. Name it `devopsflow-ecs-execution-role` and create it.
4. Select it as the Task execution role in the ECS task definition `devopsflow-task`.

The application has no task role of its own, because it never calls AWS.

## Why two roles

Jenkins needs to publish and deploy. ECS only needs to pull and log. Keeping them apart limits the damage if one is misused. Each permission is limited to one repository, one service or one cluster wherever AWS allows it. Some actions (`ecr:GetAuthorizationToken`, and registering or describing task definitions) cannot be limited to one resource, so they use `*`.

## Architecture: who wears which role

```mermaid
flowchart LR
    GH["GitHub<br/>push to main"] -->|webhook| JK
    subgraph EC2["Jenkins server on EC2"]
        JK["Jenkins pipeline<br/>Maven, Docker, AWS CLI"]
    end
    R1(["devopsflow-ec2-role<br/>3 inline policies"]) -. "temporary credentials<br/>from the instance" .-> JK
    JK -->|"1. push image<br/>ecr-push-pull"| ECR[("Amazon ECR<br/>devopsflow")]
    JK -->|"2. register revision, update service<br/>ecs-deployment"| ECS["ECS service<br/>devopsflow-service"]
    JK -->|"3. find task and its IP<br/>ecs-task-discovery"| ECS
    ECS -->|starts| TASK["Fargate task<br/>container port 8080"]
    R2(["devopsflow-ecs-execution-role<br/>AmazonECSTaskExecutionRolePolicy"]) -. worn by ECS at start .-> ECS
    ECR -->|"4. image pulled"| TASK
    TASK -->|"5. logs"| CW["CloudWatch Logs<br/>/ecs/devopsflow"]
    JK -->|"6. health and smoke test"| TASK
```

How to read the diagram: dotted lines mean "this badge is being worn here". Solid lines are actions or network traffic, numbered in the order they happen. The numbered steps are: 1 upload the packaged app, 2 and 3 tell AWS which version to run, 4 AWS fetches the packaged app, 5 the app's log messages are stored, 6 Jenkins checks that the app answers correctly. The running app itself wears no badge.

## Sequence: one deployment from start to finish

```mermaid
sequenceDiagram
    participant J as Jenkins
    participant IAM as IAM and instance credentials
    participant E as Amazon ECR
    participant S as ECS service
    participant F as Fargate task
    J->>IAM: AWS CLI asks for credentials of devopsflow-ec2-role
    IAM-->>J: temporary keys, rotated automatically
    J->>E: GetAuthorizationToken, then docker login
    J->>E: BatchCheckLayerAvailability, then upload layers
    J->>E: PutImage tag build-N
    J->>E: DescribeImages, read the digest
    J->>S: DescribeServices and DescribeTaskDefinition
    J->>S: RegisterTaskDefinition, PassRole for the execution role
    J->>S: UpdateService to the new revision
    S->>F: start task wearing devopsflow-ecs-execution-role
    F->>E: pull image layers, write logs to CloudWatch
    J->>S: ListTasks and DescribeTasks
    J->>F: GET health, then smoke test on port 8080
```

## How it works, step by step

1. **The role is attached to the server.** In the AWS console you tell AWS that the build server may wear `devopsflow-ec2-role`. The role's trust policy is what allows a server of this kind (an EC2 machine) to wear it.
2. **Temporary passwords appear.** The server automatically receives short-lived credentials from AWS and gets new ones every few hours, so no permanent AWS password or key is stored anywhere. The AWS command-line tool that Jenkins uses finds them on its own.
3. **Every request is checked.** For each request AWS asks: is this action in the role's list, does it apply to an allowed resource, and are any extra conditions met? If yes, it goes through. If nothing matches, AWS refuses by default.

## What each action does

### Push to ECR (policy `ecr-push-pull`)

| Action | Purpose in this project |
| --- | --- |
| `ecr:GetAuthorizationToken` | Gives Jenkins a temporary registry password for `docker login`. It cannot be limited to one repository, so it uses `*`. |
| `ecr:BatchCheckLayerAvailability` | Docker asks which layers ECR already has, so only new layers are uploaded. |
| `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload` | Start, send and finish the upload of each new layer. |
| `ecr:PutImage` | Saves the image under its label, for example `build-12`. Refused if that label already exists, because labels in this repository can never be overwritten. |
| `ecr:DescribeImages` | Reads the image's digest (its fingerprint), which the deploy step uses to run exactly this image. |
| `ecr:DescribeRepositories` | Looks up the repository's details. The Jenkinsfile does not call it directly. |
| `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage` | The pull half of the policy. The pipeline itself only pushes. |

### Deploy to ECS (policies `ecs-deployment` and `ecs-task-discovery`)

| Action | Purpose in this project |
| --- | --- |
| `ecs:DescribeServices` | Reads the service, and is what `aws ecs wait services-stable` checks until the deployment settles. |
| `ecs:DescribeTaskDefinition` | Reads the current recipe (image, CPU, memory, port, logging, execution role). |
| `ecs:RegisterTaskDefinition` | Saves the recipe with the new image digest as a new numbered revision. |
| `iam:PassRole` | Needed because the recipe names the execution role. Limited to that one role and only to `ecs-tasks.amazonaws.com`. |
| `ecs:UpdateService` | Points the service at the new revision, so ECS replaces the running task. |
| `ecs:ListTasks`, `ecs:DescribeTasks` | Find the running task and read its revision, image digest and private IP for the health and API checks. |

### Starting the container (role `devopsflow-ecs-execution-role`)

`AmazonECSTaskExecutionRolePolicy` lets ECS log in to ECR and pull the image (`GetAuthorizationToken`, `BatchCheckLayerAvailability`, `GetDownloadUrlForLayer`, `BatchGetImage`) and write the container's output to CloudWatch Logs (`logs:CreateLogStream`, `logs:PutLogEvents`).

### Trust policies

`sts:AssumeRole` for `ec2.amazonaws.com` lets the Jenkins server wear its role. `sts:AssumeRole` for `ecs-tasks.amazonaws.com` lets ECS tasks wear the execution role.

## What the roles are not allowed to do

The Jenkins role cannot create or delete repositories, clusters or services, and it cannot read IAM. Those were created by hand in the console. A command such as `aws ecs create-cluster` from the Jenkins server fails with AccessDenied.
