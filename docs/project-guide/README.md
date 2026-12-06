# project-guide

Everything needed to build the delivery pipeline from scratch. Step numbers in the project document match the files here. Start with [`START_HERE.md`](START_HERE.md).

| File or folder | What it is |
| --- | --- |
| `DevOpsFlow — Automated CI-CD Deployment to AWS Fargate.pdf` / `.md` | The full step-by-step project document, with screenshots |
| [`START_HERE.md`](START_HERE.md) | Which file to use at which step, and how to reuse the project |
| [`VALIDATION.txt`](VALIDATION.txt) | Results of the local file checks (shell syntax and line endings) |
| `Dockerfile`, `Jenkinsfile` | Copies of the root files as documented |
| `Jenkinsfile.bootstrap` | A pipeline without the deploy stage, used once to push the very first image (ECS cannot create the service until an image exists) |
| [`setup/`](setup/README.md) | Eight scripts that install and verify the Jenkins server |
| [`../../iam/`](../../iam/README.md) | The two AWS IAM roles (moved to the repository root) |
| [`templates/`](templates/README.md) | Reusable pipeline copies with placeholders |
| [`scripts/`](scripts/README.md) | Copy of the API smoke test |
| `evidence/` | Screenshots: ECR repository, Fargate service, webhook-triggered build, successful deployment |
