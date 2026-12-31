# GitHub Workflow Demo – CI/CD with GitHub Actions, Docker, Amazon ECR & EC2

## 1. Project Overview

This project demonstrates how to build and deploy a Spring Boot application using GitHub Actions, Docker, Amazon Elastic Container Registry (ECR), and Amazon EC2.

The objective is to understand how CI/CD automation works and how Docker images can be stored in a private AWS ECR repository and deployed on an EC2 instance.

### Architecture

```text
Developer
    |
    | Git Push
    v
GitHub Repository
    |
    v
GitHub Actions Workflow
    |
    | Build Docker Image
    v
Docker Image
    |
    | Push
    v
Amazon ECR
    |
    | Pull Image
    v
Amazon EC2
    |
    | Docker Run
    v
Spring Boot Application
```

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Java 25 | Application development |
| Spring Boot 4.2.0 | Backend application |
| Maven | Build management |
| Docker | Application containerization |
| GitHub Actions | CI/CD automation |
| AWS ECR | Docker image registry |
| AWS EC2 | Application deployment |
| AWS IAM | Access management and permissions |

## 3. CI/CD Workflow

The GitHub Actions workflow automates the Docker image build and push process.

### Workflow steps

1. Developer pushes application code to GitHub.
2. GitHub Actions workflow gets triggered.
3. Application Docker image is built using the Dockerfile.
4. GitHub Actions authenticates with AWS.
5. Docker image is tagged with the Git commit SHA.
6. Docker image is pushed to the Amazon ECR repository.

### Docker Image Repository

- AWS Region: `ap-south-1`
- ECR Repository: `github-workflow-app-demo`
- Image Tag: Git commit SHA

Example image URI:

```text
525666468717.dkr.ecr.ap-south-1.amazonaws.com/github-workflow-app-demo:<TAG>
```

Using the Git commit SHA as the image tag helps identify which source-code version was used to build the image.

## 4. AWS ECR Configuration

Amazon ECR is used as a private Docker image repository.

The GitHub Actions workflow pushes the application image to ECR.

Example:

```bash
docker push \
525666468717.dkr.ecr.ap-south-1.amazonaws.com/github-workflow-app-demo:<TAG>
```

## 5. EC2 Configuration and ECR Access

An EC2 instance is used to deploy and run the Docker image.

### IAM Role Configuration

An IAM role was created and attached to the EC2 instance.

**IAM Role:** `EC2-ECR-Pull-Role`

**AWS Managed Policy:**

`AmazonEC2ContainerRegistryReadOnly`

This policy allows EC2 to authenticate with ECR and download private Docker images.

Instead of configuring permanent AWS access keys on EC2, the instance uses temporary credentials provided through its IAM role.

### Verify IAM Role

```bash
aws sts get-caller-identity
```

This command verifies the AWS identity associated with the EC2 instance.

## 6. Deploy Docker Image on EC2

### Step 1: Install Docker

For Ubuntu EC2:

Install Docker using the official Docker installation instructions.

Verify installation:

```bash
docker --version
```

### Step 2: Authenticate Docker with ECR

```bash
aws ecr get-login-password \
  --region ap-south-1 \
  | sudo docker login \
  --username AWS \
  --password-stdin 525666468717.dkr.ecr.ap-south-1.amazonaws.com
```

Expected output:

```text
Login Succeeded
```

### Step 3: Pull Docker Image

```bash
sudo docker pull \
525666468717.dkr.ecr.ap-south-1.amazonaws.com/github-workflow-app-demo:<TAG>
```

### Step 4: Verify Downloaded Image

```bash
sudo docker images
```

### Step 5: Run Docker Container

```bash
sudo docker run -d \
  --name github-workflow-app \
  -p 8080:8081 \
  --restart unless-stopped \
  525666468717.dkr.ecr.ap-south-1.amazonaws.com/github-workflow-app-demo:<TAG>
```

**Port Mapping:**

- EC2 Host Port: `8080`
- Container Port: `8081`
- Spring Boot Tomcat Port: `8081`

Docker forwards incoming traffic on EC2 port 8080 to the application running on container port 8081.

## 7. Verify Deployment

### Check Running Container

```bash
sudo docker ps
```

### Check Application Logs

```bash
sudo docker logs github-workflow-app
```

### Test Application from EC2

Hello endpoint:

```bash
curl http://localhost:8080/hello
```

Expected response:

```text
Hello from GitWorkFlow
```

Application health endpoint:

```bash
curl http://localhost:8080/actuator/health
```

Expected response:

```json
{
  "groups": [
    "liveness",
    "readiness"
  ],
  "status": "UP"
}
```

### Access Application Externally

```text
http://<EC2_PUBLIC_IP>:8080/hello
```

Example:

```text
http://13.203.232.202:8080/hello
```

**Important:** Configure the EC2 Security Group to allow inbound TCP traffic on port `8080` from your intended client IP range.

## 8. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker images` | List downloaded images |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker pull <image>` | Download image |
| `docker run -d` | Start container in background |
| `docker logs <container>` | View application logs |
| `docker stop <container>` | Stop container |
| `docker rm <container>` | Remove container |
| `docker restart <container>` | Restart container |

## 9. Key Learnings

Through this project, the following concepts were explored:

- Understanding GitHub Actions and CI/CD workflows.
- Building Docker images through GitHub Actions.
- Pushing Docker images to Amazon ECR.
- Understanding AWS IAM roles and permissions.
- Attaching IAM roles to EC2 instances.
- Using temporary AWS credentials instead of permanent access keys.
- Authenticating Docker with a private ECR registry.
- Pulling Docker images from ECR onto EC2.
- Running Spring Boot applications inside Docker containers.
- Understanding Docker host and container port mapping.
- Verifying application deployment using Docker logs and Spring Boot Actuator.

## 10. Future Enhancements

- Automate EC2 deployment directly through GitHub Actions.
- Implement AWS Systems Manager (SSM) for remote deployment.
- Add automated application health checks.
- Implement Docker image versioning and rollback.
- Integrate SonarQube for code quality analysis.
- Integrate Trivy for Docker image vulnerability scanning.
- Implement deployment notifications.

---

## Project Status

**Completed:** GitHub Actions Docker image build and ECR push, followed by manual EC2 deployment.

**Next Goal:** Automate the complete deployment process so that every successful image push can trigger an EC2 application update.

