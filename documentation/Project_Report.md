# GitOps Workflow Using ArgoCD on Kubernetes

## 1. Project Overview

This project demonstrates the implementation of a GitOps workflow using ArgoCD and Kubernetes. The application is containerized using Docker, and its Kubernetes configuration files are stored in a GitHub repository. ArgoCD continuously monitors the repository and automatically synchronizes changes with the Kubernetes cluster.

## 2. Objectives

- Containerize a web application using Docker.
- Deploy the application on Kubernetes using Minikube.
- Store Kubernetes manifests in GitHub.
- Install and configure ArgoCD.
- Implement automatic synchronization between GitHub and Kubernetes.
- Verify application health and deployment status.

## 3. Tools and Technologies

- Docker
- Kubernetes
- Minikube
- ArgoCD
- Git
- GitHub
- YAML
- Nginx
- Windows PowerShell

## 4. Project Implementation

### Step 1: Docker Containerization
Created a Dockerfile using the Nginx Alpine image and copied the application HTML file into the web server directory. Built and tested the Docker image locally.

### Step 2: GitHub Integration
Created a GitHub repository and uploaded the application source code and Kubernetes deployment manifests.

### Step 3: Kubernetes Deployment
Started a local Kubernetes cluster using Minikube. Created Deployment and NodePort Service YAML files and deployed the application.

### Step 4: ArgoCD Installation
Installed ArgoCD in the Kubernetes cluster and accessed its dashboard using port forwarding.

### Step 5: GitOps Application Configuration
Created the ArgoCD application using the GitHub repository URL, main branch, and k8s directory. Configured automatic synchronization, pruning, and self-healing.

### Step 6: Auto-Synchronization Testing
Updated the Kubernetes deployment replica count from 2 to 3 in the GitHub repository. ArgoCD detected the change and synchronized the deployment automatically.

## 5. Results

The application was successfully deployed and managed through ArgoCD.

Deployment verification:

- Desired replicas: 3
- Ready replicas: 3
- Updated replicas: 3
- Available replicas: 3
- Pod status: Running
- ArgoCD application health: Healthy

## 6. Conclusion

Successfully implemented a GitOps workflow using Docker, Kubernetes, GitHub, and ArgoCD. The project demonstrated automated deployment synchronization, Kubernetes application management, and infrastructure consistency through version-controlled configuration files.

## 7. GitHub Repository

https://github.com/deepikaramesh08092006-create/GitOps-ArgoCD-Project