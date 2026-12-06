# policies

AWS IAM files, one per role. IAM decides who may do what in AWS. These files are reference documents for the AWS console and are not run as scripts. Replace `YOUR_ACCOUNT_ID` and `YOUR_REGION` first.

| File | Role | Who wears it |
| --- | --- | --- |
| `devopsflow-ec2-role.json` | `devopsflow-ec2-role` | The Jenkins server, so it can publish images and deploy |
| `devopsflow-ecs-execution-role.json` | `devopsflow-ecs-execution-role` | ECS Fargate, so it can pull the image and write logs |

Each file has the same layout:

| Section | Meaning |
| --- | --- |
| `TrustPolicy` | Who is allowed to wear the role (EC2 machines, or ECS tasks) |
| `InlinePolicies` | What the wearer may do, one named policy per entry |
| `ManagedPolicies` | Ready-made AWS policies to attach |

## devopsflow-ec2-role

| Inline policy | What it allows |
| --- | --- |
| `ecr-push-pull` | Log in to ECR and push or read images in the `devopsflow` repository only |
| `ecs-deployment` | Register task definitions, update the one ECS service, and hand the execution role to ECS (`iam:PassRole`) |
| `ecs-task-discovery` | Find the running task in this cluster so Jenkins can run its health checks |

## devopsflow-ecs-execution-role

No inline policies. It uses AWS's managed `AmazonECSTaskExecutionRolePolicy`, which lets ECS pull from ECR and write to CloudWatch Logs.

## Using the files in the console

The IAM console takes one JSON document at a time, so copy each section separately: paste `TrustPolicy` under Trust relationships, and paste the content of each `InlinePolicies` entry into Permissions, Create inline policy, JSON, using the entry's name as the policy name. Attach the managed policy by name.

Each role gets only what it needs (least privilege), and no AWS keys are stored on the server.
