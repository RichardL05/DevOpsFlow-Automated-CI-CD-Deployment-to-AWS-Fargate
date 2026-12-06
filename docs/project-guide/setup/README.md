# setup

Bash scripts for the Ubuntu server (an AWS EC2 machine) that runs Jenkins. Run them on that server, in order, with `bash setup/<file>`. They are not for Windows PowerShell. Several use `sudo`.

| Script | What it does |
| --- | --- |
| `01-install-jenkins.sh` | Installs Jenkins, plus Java 21, Git, Python 3 and curl, and starts it |
| `02-unlock-jenkins.sh` | Shows the one-time admin password needed for the first Jenkins login. Never share or commit it. |
| `03-install-docker.sh` | Installs Docker Engine from Docker's official source |
| `04-allow-jenkins-docker.sh` | Lets the Jenkins user run Docker, then restarts Jenkins. Run it only between builds. |
| `05-install-java-maven.sh` | Installs Java 17 and Maven, which build the application |
| `06-verify-java-maven.sh` | Confirms Java and Maven work for the Jenkins user |
| `07-install-aws-cli.sh` | Installs the AWS command-line tool |
| `08-verify-aws-role.sh` | Confirms the server has its AWS permissions by asking AWS "who am I?". Attach the IAM role first. |

Each script stops at the first error instead of continuing half-installed.
