# Spring Boot E-Commerce Application Deployment on Kubernetes

## Overview
This project demonstrates the deployment of a Spring Boot e-commerce REST API on a Kubernetes cluster running on AWS EC2. The application is containerized using Docker and the deployment process is automated using a Jenkins CI/CD pipeline.

The application exposes REST APIs for managing product categories and products, and it is accessed externally through a Kubernetes NodePort service.

## Technologies Used
- Java 17
- Spring Boot
- Spring Data JPA
- Spring Data REST
- MySQL
- Maven
- Docker
- Kubernetes (Minikube)
- Jenkins
- AWS EC2 (Ubuntu)

## Architecture
```
GitHub Code
    |
    v
Jenkins CI/CD Pipeline
    |
    v
Maven Build -> Docker Image
    |
    v
Kubernetes Deployment (Pod)
    |
    v
NodePort Service (30791)
    |
    v
User Browser
```

## Prerequisites
- AWS EC2 Ubuntu instance
- Java 17
- Maven
- Docker
- kubectl
- Minikube
- Jenkins
- MySQL

Open the following ports in the EC2 Security Group:
- `22` - SSH
- `8080` - Jenkins
- `30791` - Application

## Clone the Repository
```bash
git clone https://github.com/abhithapmurali123/01_products_api.git
cd 01_products_api
```

## Project Structure
```
.
├── src/
├── target/
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── Jenkinsfile
├── pom.xml
└── README.md
```

## Build the Application
```bash
mvn clean package -DskipTests
```

## Dockerfile
```dockerfile
FROM openjdk:17-jdk-slim
COPY target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## Build Docker Image
```bash
docker build -t ecommerce-app:latest .
```

## Start Kubernetes Cluster
```bash
minikube start --driver=docker
kubectl get nodes
```

## Deploy to Kubernetes
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

## Verify Deployment
```bash
kubectl get pods
kubectl get svc
kubectl get deployments
```

Expected output: Pod status should be `Running` and the service should show NodePort `30791`.

## Access the Application
Open in browser:
```
http://<EC2-Public-IP>:30791/api/products
```

## API Testing

### 1. Create Product Category
```bash
curl -X POST http://localhost:30791/api/product-category \
-H "Content-Type: application/json" \
-d '{"categoryName":"Electronics"}'
```

### 2. Create Product
```bash
curl -X POST http://localhost:30791/api/products \
-H "Content-Type: application/json" \
-d '{
  "sku": "LAP-001",
  "name": "Laptop",
  "description": "Gaming Laptop",
  "unitPrice": 75000,
  "imageUrl": "assets/images/products/laptop.jpg",
  "active": true,
  "unitsInStock": 10,
  "category": "http://localhost:30791/api/product-category/1"
}'
```

### 3. Get All Products
```bash
curl http://localhost:30791/api/products
```

## Jenkins CI/CD Pipeline
The Jenkins pipeline automates the following stages:
1. Checkout code from GitHub
2. Build application using Maven
3. Build Docker image
4. Deploy to Kubernetes using `kubectl apply`

### Jenkinsfile
```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/abhithapmurali123/01_products_api.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t ecommerce-app:latest .'
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
                sh 'kubectl apply -f service.yaml'
            }
        }
    }
}
```

## Result
- Kubernetes pod is running successfully
- Application is accessible through NodePort `30791`
- Product category and product data are stored in the database
- `GET /api/products` returns `totalElements: 1` with the Laptop product

## Conclusion
This project successfully demonstrates containerization with Docker, orchestration with Kubernetes, cloud hosting on AWS EC2, and CI/CD automation using Jenkins for a Spring Boot e-commerce application.
