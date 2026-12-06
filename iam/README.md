# iam: the two AWS roles

IAM is the part of AWS that decides who may do what. This project uses two roles. Each role has its own folder, and every JSON file in it is a complete document that can be pasted into the AWS console exactly as it is, after replacing `YOUR_ACCOUNT_ID` and `YOUR_REGION` where they appear.

The files are numbered in the order to use them: the trust policy first, then the permission policies.

| Role | Worn by | What it is for |
| --- | --- | --- |
| `devopsflow-ec2-role` | The Jenkins server (EC2) | Lets Jenkins push images to ECR and deploy to ECS |
| `devopsflow-ecs-execution-role` | ECS Fargate | Lets ECS pull the image from ECR and write the container's logs |

Two terms:
- A **trust policy** says who may wear the role (here: EC2 machines, or ECS tasks).
- A **permission policy** says what the wearer may do.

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

Dotted lines show a role being worn. Solid lines show actions or traffic. The application container itself wears no role.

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

1. **The role is attached to the server.** AWS wraps `devopsflow-ec2-role` in an instance profile. Its trust policy lets an EC2 machine wear it.
2. **Temporary keys appear.** The instance receives short-lived credentials from the instance metadata service. They rotate by themselves, so no AWS key is ever stored. The AWS CLI finds them automatically.
3. **Every AWS call is checked.** AWS looks at the role's policies: is the action listed, does the resource match, is any condition met. A matching Allow lets the call through. Anything else is denied by default.

## What each action does

### Push to ECR (policy `ecr-push-pull`)

| Action | Purpose in this project |
| --- | --- |
| `ecr:GetAuthorizationToken` | Gives Jenkins a temporary registry password for `docker login`. It cannot be limited to one repository, so it uses `*`. |
| `ecr:BatchCheckLayerAvailability` | Docker asks which layers ECR already has, so only new layers are uploaded. |
| `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload` | Start, send and finish the upload of each new layer. |
| `ecr:PutImage` | Saves the image under its tag, for example `build-12`. Refused if the tag already exists, because the repository is immutable. |
| `ecr:DescribeImages` | Reads the image's digest (its fingerprint), which the deploy step needs. |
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
