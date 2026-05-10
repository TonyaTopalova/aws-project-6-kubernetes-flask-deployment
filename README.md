# AWS Project 6 - Kubernetes Flask Deployment

## Project Overview

This project demonstrates how to deploy a Dockerized Flask application on Kubernetes running inside an AWS EC2 instance using Minikube.

The project covers the complete DevOps workflow including:

- Docker containerization
- Kubernetes deployments and services
- AWS EC2 infrastructure
- Docker Hub image hosting
- Public cloud deployment

---

## Technologies Used

- Python
- Flask
- Docker
- Kubernetes
- Minikube
- AWS EC2
- Docker Hub
- Ubuntu Linux
- kubectl

---

## Project Architecture

```text
User Browser
       │
       ▼
AWS EC2 Instance
       │
       ▼
Minikube Kubernetes Cluster
       │
       ▼
Kubernetes Service
       │
       ▼
Flask Pods (2 Replicas)
       │
       ▼
Docker Container
```

---

## Project Structure

```text
aws-project-6-kubernetes-flask-deployment/
│
├── app/
│   ├── app.py
│   └── requirements.txt
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── screenshots/
│
├── Dockerfile
├── .gitignore
└── README.md
```

---

## Docker Build

### Build Docker Image

```bash
docker build -t flask-k8s-app .
```

### Run Docker Container

```bash
docker run -p 5000:5000 flask-k8s-app
```

---

## Docker Hub

### Tag Docker Image

```bash
docker tag flask-k8s-app tonyatopalova/flask-k8s-app:latest
```

### Push Image to Docker Hub

```bash
docker push tonyatopalova/flask-k8s-app:latest
```

---

## Kubernetes Deployment

### Apply Deployment

```bash
kubectl apply -f deployment.yaml
```

### Apply Service

```bash
kubectl apply -f service.yaml
```

### Check Running Pods

```bash
kubectl get pods
```

### Check Services

```bash
kubectl get services
```

---

## AWS EC2 Setup

### EC2 Configuration

- Ubuntu Server 24.04 LTS
- t3.small Instance
- Docker installed
- Minikube installed
- kubectl installed

### Open Ports

| Port | Purpose |
|------|----------|
| 22 | SSH |
| 80 | HTTP |
| 5000 | Flask Application |
| 30080 | Kubernetes NodePort |

---

## Public Deployment

The Flask application was successfully deployed publicly on AWS EC2 using Kubernetes and Minikube.

Example URL:

```text
http://PUBLIC-IP:5000
```

---

---

## Project Screenshots

### AWS Kubernetes Live Application

![AWS Kubernetes Live App](screenshots/aws-kubernetes-live-app.png)

---

### AWS Kubernetes Pods and Services

![AWS Kubernetes Pods](screenshots/aws-kubernetes-pods-services.png)

---

### AWS Minikube Running

![AWS Minikube](screenshots/aws-minikube-running.png)

---

### Kubernetes Flask Application

![Kubernetes Flask App](screenshots/kubernetes-flask-app-running.png)

---

### Kubernetes Pods Running

![Kubernetes Pods](screenshots/kubernetes-pods-running.png)

---

### Docker Container Running

![Docker Container](screenshots/docker-container-running.png)

### Final Public AWS Deployment

- aws-kubernetes-live-app.png

---

## Learning Outcomes

Through this project I learned:

- Docker containerization
- Kubernetes deployments
- Kubernetes services
- Pod management
- AWS EC2 administration
- Docker Hub workflows
- Linux server management
- Public cloud deployments
- Kubernetes troubleshooting

---

## Future Improvements

Future Project 7 will include:

- Helm
- Kubernetes Ingress
- HTTPS
- Domain configuration
- Monitoring with Prometheus and Grafana
- CI/CD pipelines

---

## Author

Tonya Topalova