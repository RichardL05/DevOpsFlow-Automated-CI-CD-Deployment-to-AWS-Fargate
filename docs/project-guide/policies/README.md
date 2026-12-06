# policies

AWS IAM files. IAM decides who may do what in AWS. These files are pasted into the AWS console, not run. Replace `YOUR_ACCOUNT_ID` and `YOUR_REGION` first.

Two roles are involved: one worn by the Jenkins server (to publish and deploy) and one worn by ECS (to pull the image and write logs).

| File | Used for |
| --- | --- |
| `ec2-trust.json` | Trust policy of the Jenkins server's role: lets EC2 machines use the role |
| `ecr-push-pull.json` | Lets Jenkins log in to ECR and push or read images in the `devopsflow` repository only |
| `ecs-deployment.json` | Lets Jenkins register task definitions, update the one ECS service, and hand the execution role to ECS |
| `ecs-task-discovery.json` | Lets Jenkins find the running task in this cluster so it can run the health checks |
| `ecs-execution-trust.json` | Trust policy of the ECS execution role: lets ECS tasks use it. Also attach AWS's managed `AmazonECSTaskExecutionRolePolicy`. |

Each grants only what is needed (least privilege), and no AWS keys are stored on the server.
