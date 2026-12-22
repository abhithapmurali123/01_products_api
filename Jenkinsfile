pipeline {
    agent any

    tools {
        maven "Maven-3.9.12"
    }

    stages {
        stage('Git Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/abhithapmurali123/01_products_api.git'
            }
        }
        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Docker Image') {
            steps {
                sh 'docker build -t abhithamurali/products_api .'
            }
        }
        stage('Docker Image Push') {
            steps {
                withCredentials([string(credentialsId: 'docker_pwd', variable: 'docker_pwd')]) {
                    sh 'echo $docker_pwd | docker login -u abhithamurali --password-stdin'
                    sh 'docker push abhithamurali/products_api'
                }
            }
        }
        stage('K8s Deployment') {
            steps {
                sh 'kubectl apply -f Deployment.yml'
            }
        }
    }
}
