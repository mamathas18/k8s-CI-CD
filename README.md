🚀 End-to-End CI/CD Pipeline for Nginx Web Application
📌 Overview

This project demonstrates a complete CI/CD pipeline for deploying a containerized Nginx web application on a Kubernetes cluster using Jenkins.
The pipeline automatically deploys Kubernetes manifests, including Deployment, Service, and Horizontal Pod Autoscaler (HPA), providing a fully automated, production-ready workflow.

🛠️ Technologies Used

Docker – Containerize the Nginx web app

Nginx – Web server hosting static content

Kubernetes – Orchestrates container deployment

Jenkins – Automates the CI/CD pipeline

Git & GitHub – Version control

Linux (Ubuntu) – Development environment

📁 Project Structure

All files are in the root directory for simplicity:

nginx-k8s-ci-cd-project/
├── Dockerfile        # Custom Docker image for Nginx app
├── Jenkinsfile       # Jenkins pipeline configuration
├── index.html        # Static web page
├── deployment.yaml   # Kubernetes Deployment manifest
├── svc.yaml          # Kubernetes Service manifest
└── hpa.yaml          # Kubernetes Horizontal Pod Autoscaler

✅ Keeping all files in the root ensures easy access and version control. No nested folders.

🐳 Docker

Created a custom Docker image for the Nginx web application

Hosted a simple static HTML page

Docker image pushed to Docker Hub for deployment

☸️ Kubernetes Configuration
Deployment

2 replicas

CPU resource limits defined

Container port: 80

Horizontal Pod Autoscaler (HPA)

Minimum replicas: 2

Maximum replicas: 5

CPU utilization-based scaling

Service

Type: NodePort

Exposes the application externally

⚠️ Important: Make sure your KUBECONFIG file is accessible and correctly configured to point to your Kubernetes cluster. Deployments will fail if it is misconfigured or has insufficient permissions.

🔄 Jenkins Pipeline

The Jenkins pipeline:

Connects to the Kubernetes cluster via KUBECONFIG

Automatically deploys Kubernetes manifests

Enables continuous integration & continuous deployment (CI/CD)

🎯 Key Features

✅ Containerized web application

✅ Automated deployment via Jenkins

✅ Kubernetes Deployment & Service

✅ Horizontal Pod Autoscaling

✅ Infrastructure as Code (IaC)

✅ Version controlled with Git

📌 How to Run

Clone the GitHub repository

Build and push the Docker image to Docker Hub

Configure KUBECONFIG in Jenkins

Run the Jenkins pipeline

Access the web application using the assigned NodePort

👩‍💻 Author

Mamatha S
