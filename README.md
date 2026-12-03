
# Netflix- DevSecOps CI/CD Pipeline


<img width="1536" height="1024" alt="Netflix-CICD-Workflow" src="https://raw.githubusercontent.com/omkarawaregithub/netflix-web-app/refs/heads/main/Netflix%20Web%20App%20DevSecOps%20Pipeline.png" />

Project Overview

This project implements an end-to-end DevSecOps pipeline for a Netflix Clone web application. It automates the software delivery lifecycle, from source code management and code quality analysis to vulnerability scanning, containerization, and Kubernetes deployment.

The pipeline integrates security scanning and code quality checks into the CI/CD process to help identify potential issues before deploying the application.

The primary objective is to gain hands-on experience with industry-relevant DevOps tools, CI/CD automation, container orchestration, and DevSecOps practices.

Key Features

CI/CD Automation: Automated build and deployment using Jenkins.

Source Code Management: Git and GitHub integration.

Code Quality: Static code analysis using SonarQube.

Security Scanning: Filesystem vulnerability scanning using Trivy.

Containerization: Automated Docker image creation.

Image Security: Vulnerability scanning of Docker images using Trivy.

Container Registry: Automated image publishing to Docker Hub.

Orchestration: Application deployment on Kubernetes (K3s).

Notifications: Email alerts for pipeline execution status.

Automation: End-to-end deployment with minimal manual intervention.

Technology Stack

Category

Technology

Version Control

Git, GitHub

CI/CD Automation

Jenkins

Code Quality

SonarQube

Security Scanning

Trivy

Containerization

Docker

Container Registry

Docker Hub

Container Orchestration

Kubernetes (K3s)

Frontend

HTML, CSS, JavaScript

Operating System

Ubuntu Linux

Project Structure

Netflix-Web-APP/
│
├── Jenkinsfile
├── index.html
├── index.css
├── index.js
└── README.md

CI/CD Pipeline Architecture

The pipeline follows an automated workflow:

       Developer
           |
           ▼
       GitHub
           |
           ▼
    Jenkins Pipeline
           |
           ▼
    SonarQube Analysis
           |
           ▼
    Trivy Filesystem Scan
           |
           ▼
     Docker Image Build
           |
           ▼
    Trivy Image Scan
           |
           ▼
      Docker Hub Push
           |
           ▼
    Kubernetes (K3s)
           |
           ▼
    Application Deployment
           |
           ▼
    Email Notification

Pipeline Stages

1. Source Code Checkout

Jenkins retrieves the latest application source code from the GitHub repository.

2. SonarQube Code Analysis

SonarQube performs static code analysis to identify potential bugs, code smells, and maintainability issues.

3. Trivy Filesystem Scan

Trivy scans the project filesystem to detect known vulnerabilities in supported dependencies and files.

4. Docker Image Build

Jenkins builds a Docker image containing the Netflix Clone application.

5. Docker Image Vulnerability Scan

Trivy scans the generated Docker image to identify known vulnerabilities in its packages and dependencies.

6. Push Image to Docker Hub

The Docker image is published to Docker Hub for centralized storage and distribution.

7. Kubernetes Deployment

The application is deployed to a Kubernetes (K3s) cluster using Kubernetes deployment resources.

8. Email Notification

Jenkins sends an email notification indicating the pipeline execution result.

Prerequisites

Make sure the following tools and services are available:

Git and GitHub account

Jenkins server

Docker Engine

SonarQube server

Trivy

Docker Hub account

Kubernetes (K3s) cluster

kubectl

Ubuntu Linux environment

Installation & Setup

1. Clone the Repository

git clone https://github.com/omkarawaregithub/netflix-web-app.git

cd netflix-web-app

2. Configure Jenkins

Install the required Jenkins plugins.

Configure GitHub repository integration.

Configure the SonarQube server and authentication token.

Configure Docker Hub credentials.

Install and configure Trivy.

Configure Kubernetes cluster access.

Configure Jenkins email notification settings.

Create a Jenkins Pipeline job using the repository's Jenkinsfile.

3. Execute the Pipeline

Start the pipeline using Build Now in Jenkins.

Jenkins will automatically execute the configured stages:

Checkout source code.

Perform SonarQube analysis.

Run Trivy filesystem scan.

Build the Docker image.

Scan the Docker image.

Push the image to Docker Hub.

Deploy the application to Kubernetes.

Send email notifications.

Access the Deployed Application

After successful deployment, access the application using the Kubernetes node's IP address and configured NodePort.

http://<K3S-NODE-IP>:30080

Example:

http://192.168.1.100:30080

Note: Ensure that the Kubernetes Service is configured with NodePort 30080 and the required network access is allowed.

Security Integration

Security is integrated into multiple stages of the pipeline.

Tool

Purpose

SonarQube

Static code quality analysis

Trivy Filesystem

Filesystem vulnerability scanning

Trivy Image Scan

Docker image vulnerability scanning

These integrations help identify potential security and quality issues before application deployment.

Learning Outcomes

Through this hands-on project, I gained practical experience in:

Designing and implementing Jenkins CI/CD pipelines.

Integrating SonarQube into automated workflows.

Performing filesystem and container image security scans.

Building and managing Docker images.

Publishing container images to Docker Hub.

Deploying applications on Kubernetes using K3s.

Managing Linux-based DevOps environments.

Automating deployment notifications through Jenkins.

Author

Omkar Aware

Aspiring DevOps / DevSecOps Engineer

Interested in CI/CD Automation, AWS Cloud, Linux, Docker, Kubernetes, Infrastructure Automation, and DevSecOps.

GitHub: @omkarawaregithub
