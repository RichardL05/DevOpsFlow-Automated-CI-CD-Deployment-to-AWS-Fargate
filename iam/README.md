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
