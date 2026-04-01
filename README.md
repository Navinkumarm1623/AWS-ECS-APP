# 🐍 Python App Deployment on AWS ECS via ECR

A simple Python application containerized using Docker, pushed to Amazon ECR, and deployed on Amazon ECS (Elastic Container Service) using a Fargate/EC2 task definition and service.

---

## 📁 Project Structure

```
├── app.py                  # Main Python application
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker build instructions
└── README.md               # Project documentation
```

---

## 🛠️ Tech Stack

| Layer        | Technology                    |
|--------------|-------------------------------|
| Application  | Python 3.x                    |
| Containerization | Docker                    |
| Container Registry | Amazon ECR              |
| Orchestration | Amazon ECS (Fargate / EC2)   |
| Cloud Provider | AWS                         |

---

## 🚀 Deployment Overview

This project follows a 4-stage deployment pipeline:

```
Python App  →  Docker Image  →  Amazon ECR  →  Amazon ECS
   (Code)       (Build)          (Push)         (Deploy)
```

---

## 🔧 Prerequisites

Before you begin, ensure you have the following installed and configured:

- [Python 3.x](https://www.python.org/downloads/)
- [Docker](https://docs.docker.com/get-docker/)
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) (configured with appropriate IAM permissions)
- An active AWS account

### Required AWS IAM Permissions

- `ecr:GetAuthorizationToken`
- `ecr:BatchCheckLayerAvailability`
- `ecr:PutImage`
- `ecr:InitiateLayerUpload`
- `ecs:CreateCluster`
- `ecs:RegisterTaskDefinition`
- `ecs:CreateService`
- `iam:PassRole`

---

## 📦 Step 1 — Python Application

A simple Python application built to demonstrate containerized deployment on AWS ECS.

To run locally:

```bash
# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

---

## 🐳 Step 2 — Dockerize the Application

### Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Build the Docker Image

```bash
docker build -t python-ecs-app .
```

### Test Locally

```bash
docker run -p 5000:5000 python-ecs-app
```

---

## 📤 Step 3 — Push to Amazon ECR

### 3.1 Create an ECR Repository

```bash
aws ecr create-repository \
  --repository-name python-ecs-app \
  --region us-east-1
```

### 3.2 Authenticate Docker to ECR

```bash
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS \
  --password-stdin <your-account-id>.dkr.ecr.us-east-1.amazonaws.com
```

### 3.3 Tag the Docker Image

```bash
docker tag python-ecs-app:latest \
  <your-account-id>.dkr.ecr.us-east-1.amazonaws.com/python-ecs-app:latest
```

### 3.4 Push the Image to ECR

```bash
docker push \
  <your-account-id>.dkr.ecr.us-east-1.amazonaws.com/python-ecs-app:latest
```

---

## ☁️ Step 4 — Deploy on Amazon ECS

### 4.1 Create an ECS Cluster

```bash
aws ecs create-cluster --cluster-name python-app-cluster
```

### 4.2 Register a Task Definition

Create a file `task-definition.json`:

```json
{
  "family": "python-app-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::<your-account-id>:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "python-app-container",
      "image": "<your-account-id>.dkr.ecr.us-east-1.amazonaws.com/python-ecs-app:latest",
      "portMappings": [
        {
          "containerPort": 5000,
          "protocol": "tcp"
        }
      ],
      "essential": true,
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/python-app-task",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

Register the task definition:

```bash
aws ecs register-task-definition \
  --cli-input-json file://task-definition.json
```

### 4.3 Create an ECS Service

```bash
aws ecs create-service \
  --cluster python-app-cluster \
  --service-name python-app-service \
  --task-definition python-app-task \
  --desired-count 1 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[<subnet-id>],securityGroups=[<sg-id>],assignPublicIp=ENABLED}"
```

---

## ✅ Verify Deployment

### Check ECS Service Status

```bash
aws ecs describe-services \
  --cluster python-app-cluster \
  --services python-app-service
```

### List Running Tasks

```bash
aws ecs list-tasks \
  --cluster python-app-cluster \
  --service-name python-app-service
```

### View Logs (CloudWatch)

```bash
aws logs get-log-events \
  --log-group-name /ecs/python-app-task \
  --log-stream-name ecs/python-app-container/<task-id>
```

---

## 🔁 Update the Deployment (Re-deploy)

When you make changes to the app and want to push a new version:

```bash
# 1. Build new image
docker build -t python-ecs-app .

# 2. Tag with new version
docker tag python-ecs-app:latest \
  <your-account-id>.dkr.ecr.us-east-1.amazonaws.com/python-ecs-app:latest

# 3. Push to ECR
docker push \
  <your-account-id>.dkr.ecr.us-east-1.amazonaws.com/python-ecs-app:latest

# 4. Force new ECS deployment
aws ecs update-service \
  --cluster python-app-cluster \
  --service python-app-service \
  --force-new-deployment
```

---

## 🧹 Cleanup

To avoid incurring unnecessary AWS charges:

```bash
# Delete ECS Service
aws ecs delete-service \
  --cluster python-app-cluster \
  --service python-app-service \
  --force

# Delete ECS Cluster
aws ecs delete-cluster --cluster python-app-cluster

# Delete ECR Repository
aws ecr delete-repository \
  --repository-name python-ecs-app \
  --force
```

---

## 📌 Key AWS Concepts Used

| Concept | Description |
|---|---|
| **ECR (Elastic Container Registry)** | Managed Docker container registry on AWS |
| **ECS (Elastic Container Service)** | Fully managed container orchestration service |
| **Task Definition** | Blueprint that describes how a Docker container should run |
| **ECS Service** | Ensures the desired number of task instances are always running |
| **Fargate** | Serverless compute engine for ECS — no EC2 management needed |

---

## 👨‍💻 Author

**Naveen Kumar M**  
DevOps Engineer | AWS | Docker | Kubernetes | Terraform  
🔗 [LinkedIn](https://linkedin.com/in/naveenkumarm9) | 🐙 [GitHub](https://github.com/Navinkumarm1623)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
