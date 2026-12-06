# templates

Copies of the pipeline files for reuse in another AWS account.

| File | What it is |
| --- | --- |
| `Jenkinsfile` | The full pipeline: build, test, Docker image, push to ECR, deploy to Fargate, verify |
| `Jenkinsfile.bootstrap` | The same without deployment, used once to push the first image |

Before use, replace `YOUR_ACCOUNT_ID`, `YOUR_REGION`, `YOUR_GITHUB_USER` and `YOUR_REPOSITORY`, and check that the resource names (cluster, service, repository) match yours.
