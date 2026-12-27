01 Products API – CI/CD Pipeline Project

Project Overview

This project demonstrates the implementation of a CI/CD pipeline for a Products API application using DevOps tools and technologies.

The application is developed using Java and Spring Boot, with Maven for building the application. Jenkins automates the CI/CD process, Docker containerizes the application, Docker Hub stores the Docker image, and Kubernetes manages application deployment.

Technologies Used

Technology	Purpose
Java 17	Application development
Spring Boot 3.3.4	REST API development
Maven	Build and dependency management
MySQL	Database management
Git & GitHub	Version control
Jenkins	CI/CD automation
Docker	Containerization
Docker Hub	Docker image repository
Kubernetes	Container orchestration
Ubuntu	Server environment

Project Architecture

       Developer
           |
           v
      GitHub Repository
           |
           v
         Jenkins
           |
           v
      Git Clone
           |
           v
      Maven Build
     (mvn clean package)
           |
           v
      Docker Build
           |
           v
      Docker Hub
      Image Push
           |
           v
       Kubernetes
           |
           v
      Deployment
           |
           v
        Service
           |
           v
     Products API

CI/CD Pipeline Stages

1. Git Clone

* Jenkins connects to the GitHub repository.
* Downloads the application source code from the main branch.

2. Maven Build

* Builds the Java application using Maven.
* Generates the executable JAR file.

Command:

mvn clean package

3. Docker Image Build

* Creates a Docker image using the Dockerfile.
* Packages the application and its runtime environment.

Command:

docker build -t abhithamurali/products_api .

4. Docker Image Push

* Authenticates with Docker Hub using Jenkins credentials.
* Pushes the Docker image to the Docker Hub repository.

Command:

docker push abhithamurali/products_api

5. Kubernetes Deployment

* Deploys the application using the Kubernetes YAML configuration.
* Creates a Deployment and LoadBalancer Service.

Command:

kubectl apply -f Deployment.yml

Database Configuration

The project uses MySQL as its database.

Database setup script: DB_Setup.sql

The script creates:

* Product Category table
* Product table
* Sample product records

Note: The database script drops and recreates the vinodses_ecomm schema. Back up existing data before executing it.

Project Structure

01_products_api/
│
├── src/
│   └── main/
│       └── java/
│
├── .mvn/
│
├── DB_Setup.sql
├── Deployment.yml
├── Dockerfile
├── Jenkinsfile
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md

Docker Configuration

The Dockerfile uses OpenJDK 17 and packages the generated JAR file into a Docker image.

Application port: 8080

Kubernetes Configuration

The Deployment.yml file contains:

* Kubernetes Deployment
* One application replica
* Container port: 8080
* LoadBalancer Service
* Service port: 80

How to Run the Project

Step 1: Clone the Repository

git clone https://github.com/abhithapmurali123/01_products_api.git
cd 01_products_api

Step 2: Build the Application

mvn clean package

Step 3: Build Docker Image

docker build -t abhithamurali/products_api .

Step 4: Push Docker Image

docker login
docker push abhithamurali/products_api

Step 5: Deploy to Kubernetes

kubectl apply -f Deployment.yml

Step 6: Verify Deployment

kubectl get pods
kubectl get deployments
kubectl get services

Project Outcome

Successfully implemented an automated CI/CD pipeline using Jenkins, Maven, Docker, Docker Hub and Kubernetes. The project demonstrates automated application building, Docker image creation, image publishing and Kubernetes deployment.

Conclusion

This project provides practical experience in DevOps automation, CI/CD pipeline implementation, Docker containerization and Kubernetes deployment. It demonstrates how application delivery can be automated using modern DevOps tools.

Author

Abhitha P Murali

GitHub: https://github.com/abhithapmurali123
