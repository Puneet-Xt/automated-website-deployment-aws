# 🚀 Automated Website Deployment on AWS using Docker, Kubernetes (K3s), CloudFormation & SNS

## 📌 Project Overview

This project demonstrates the complete deployment lifecycle of a containerized website using AWS cloud services and Kubernetes.

The website is containerized using Docker, pushed to Docker Hub, deployed on an AWS EC2 instance through Kubernetes (K3s), provisioned using AWS CloudFormation, and integrated with Amazon SNS for email notifications.

The project showcases Infrastructure as Code (IaC), containerization, cloud deployment, orchestration, and monitoring concepts commonly used in modern DevOps environments.

---

# 🏗️ Architecture

User
 │
 ▼
Website (HTML)
 │
 ▼
Docker Container
 │
 ▼
Docker Hub Repository
 │
 ▼
AWS CloudFormation
 │
 ▼
EC2 Instance
 │
 ▼
K3s Kubernetes Cluster
 │
 ▼
Deployment & Service
 │
 ▼
Public Website Access

SNS Topic
 │
 ▼
Email Notifications

---

# ⚙️ Technologies Used

* 🌐 HTML5
* 🐳 Docker
* 🐙 Kubernetes (K3s)
* ☁️ AWS EC2
* 📦 Docker Hub
* 🏗️ AWS CloudFormation
* 📧 Amazon SNS
* 💻 VS Code
* 🌳 Git & GitHub

---

# 📁 Project Structure

website-deployment-folder
│
├── cloudformation
│   └── template.yaml
│
├── kubernetes
│   ├── deployment.yaml
│   └── service.yaml
│
├── screenshots
│
├── website
│   ├── Dockerfile
│   └── index.html
│
└── README.md

---

# 🐳 Docker Implementation

## Build Docker Image

```bash
docker build -t website-app:v1 .
```

## Run Container Locally

```bash
docker run -d -p 8080:80 website-app:v1
```

## Verify Running Containers

```bash
docker ps
```

## Open Website

```text
http://localhost:8080
```

---

# 📦 Docker Hub Integration

## Login

```bash
docker login
```

## Tag Image

```bash
docker tag website-app:v1 <dockerhub-username>/website-app:v1
```

## Push Image

```bash
docker push <dockerhub-username>/website-app:v1
```

---

# ☁️ AWS Infrastructure Deployment

AWS CloudFormation was used to automatically provision:

* EC2 Instance
* IAM Role
* Security Group
* SNS Topic

## Deploy CloudFormation Stack

```bash
aws cloudformation create-stack
```

Infrastructure provisioning is fully automated using the provided CloudFormation template.

---

# ☸️ Kubernetes Deployment

## Apply Deployment

```bash
kubectl apply -f deployment.yaml
```

## Apply Service

```bash
kubectl apply -f service.yaml
```

## Verify Pods

```bash
kubectl get pods
```

## Verify Services

```bash
kubectl get svc
```

## Verify Nodes

```bash
kubectl get nodes
```

---

# 📧 SNS Email Notifications

Amazon SNS was configured to send email notifications.

### Features

* Subscription Confirmation
* Deployment Notification Testing
* Email Alert Integration

### Test Notification

```bash
aws sns publish \
--topic-arn <TOPIC_ARN> \
--subject "Deployment Test" \
--message "Website deployed successfully."
```

---

# 🎯 Project Features

✅ Static Website Hosting

✅ Docker Containerization

✅ Docker Hub Integration

✅ Infrastructure as Code (CloudFormation)

✅ AWS EC2 Deployment

✅ Kubernetes Orchestration (K3s)

✅ Public Service Exposure

✅ SNS Email Notifications

✅ Automated Deployment Workflow

---

# 📸 Screenshots

Add screenshots inside the `screenshots` folder and reference them here.

### Docker Container Running

![Docker Container](screenshots/docker-container.png)

### Docker Hub Repository

![Docker Hub](screenshots/dockerhub-repo.png)

### CloudFormation Stack

![CloudFormation](screenshots/cloudformation-stack.png)

### EC2 Instance Running

![EC2](screenshots/ec2-running.png)

### Kubernetes Pods

![Pods](screenshots/kubernetes-pods.png)

### Kubernetes Services

![Services](screenshots/kubernetes-services.png)

### SNS Email Notification

![SNS](screenshots/sns-email.png)

### Final Website

![Website](screenshots/final-website.png)

---

# 🚀 Learning Outcomes

Through this project I gained hands-on experience with:

* Docker Image Creation
* Container Management
* Docker Hub Registry
* AWS CloudFormation
* AWS EC2
* Kubernetes Deployments
* Kubernetes Services
* Infrastructure Automation
* Amazon SNS
* DevOps Deployment Workflow

---

# 📈 Future Enhancements

* CI/CD using GitHub Actions
* Auto Scaling
* Application Load Balancer
* Route 53 Domain Integration
* HTTPS using SSL/TLS
* Monitoring with Prometheus & Grafana

---

# 👨‍💻 Author

**Punnet Choudhary**

DevOps & Cloud Enthusiast 🚀

---

⭐ If you found this project useful, consider giving it a star.
