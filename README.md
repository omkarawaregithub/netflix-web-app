
# Netflix- DevSecOps CI/CD Pipeline


<img width="1536" height="1024" alt="Netflix-CICD-Workflow" src="https://raw.githubusercontent.com/omkarawaregithub/netflix-web-app/refs/heads/main/Netflix%20Web%20App%20DevSecOps%20Pipeline.png" />

# 🎬 Netflix Web App | DevSecOps CI/CD Pipeline

<p align="center">
  <img src="https://img.shields.io/badge/Project-DevSecOps-red?style=for-the-badge&logo=netflix&logoColor=white" />
  <img src="https://img.shields.io/badge/CI%2FCD-Jenkins-blue?style=for-the-badge&logo=jenkins&logoColor=white" />
  <img src="https://img.shields.io/badge/Container-Docker-blue?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
</p>

<p align="center">
  <b>An End-to-End DevSecOps Implementation for Automated Application Deployment</b>
</p>

<p align="center">
  <a href="https://github.com/omkarawaregithub/netflix-web-app">GitHub Repository</a> •
  <a href="#-architecture--pipeline-workflow">Pipeline Architecture</a> •
  <a href="#-installation--setup">Installation</a>
</p>

---

## 📌 Project Overview

This project demonstrates an end-to-end **DevSecOps CI/CD pipeline** for a Netflix Clone web application.

The pipeline automates the complete software delivery lifecycle using Jenkins, from source code checkout to application deployment on a Kubernetes (K3s) cluster.

It integrates code quality analysis using SonarQube, vulnerability scanning using Trivy, Docker containerization, Docker Hub image publishing, and automated Kubernetes deployment.

The main objective is to implement practical DevOps and DevSecOps practices while improving application delivery through automation, security, and container orchestration.

---

## ✨ Key Features

| Feature | Description |
|:---|:---|
| ⚙️ CI/CD Automation | Automated pipeline using Jenkins |
| 📂 Source Control | Git and GitHub integration |
| 🔍 Code Quality | Static code analysis with SonarQube |
| 🛡️ Security Scanning | Trivy filesystem vulnerability scan |
| 🐳 Containerization | Automated Docker image build |
| 🔐 Image Security | Trivy Docker image scanning |
| 📦 Image Registry | Docker Hub image publishing |
| ☸️ Orchestration | Kubernetes deployment using K3s |
| 📧 Notifications | Jenkins email notifications |
| 🚀 Automated Deployment | Reduced manual deployment effort |

---

## 🛠️ Technology Stack

| Category | Technologies |
|:---|:---|
| Version Control | Git, GitHub |
| CI/CD Automation | Jenkins |
| Code Quality | SonarQube |
| Security Scanning | Trivy |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Container Orchestration | Kubernetes (K3s) |
| Frontend | HTML, CSS, JavaScript |
| Operating System | Ubuntu Linux |

---

## 🏗️ Architecture & Pipeline Workflow

The following workflow represents the automated CI/CD process implemented in this project.

```text
                 👨‍💻 Developer
                      |
                      ▼
                📂 GitHub Repo
                      |
                      ▼
               ⚙️ Jenkins Pipeline
                      |
                      ▼
              🔍 SonarQube Analysis
                      |
                      ▼
             🛡️ Trivy Filesystem Scan
                      |
                      ▼
                🐳 Docker Build
                      |
                      ▼
               🔐 Trivy Image Scan
                      |
                      ▼
               📦 Docker Hub Push
                      |
                      ▼
             ☸️ Kubernetes (K3s)
                      |
                      ▼
              🚀 Application Live
                      |
                      ▼
              📧 Email Notification
```

---

## 🔄 CI/CD Pipeline Stages

| No. | Pipeline Stage | Description |
|:---:|:---|:---|
| 01 | Source Code Checkout | Retrieves source code from GitHub |
| 02 | SonarQube Analysis | Performs static code quality analysis |
| 03 | Trivy Filesystem Scan | Detects known vulnerabilities in project files and dependencies |
| 04 | Docker Image Build | Builds the application Docker image |
| 05 | Trivy Image Scan | Scans the Docker image for known vulnerabilities |
| 06 | Docker Hub Push | Publishes the Docker image to Docker Hub |
| 07 | Kubernetes Deployment | Deploys the application to the K3s cluster |
| 08 | Email Notification | Sends pipeline execution status through email |

---

## 📁 Project Structure

```text
netflix-web-app/
│
├── Jenkinsfile          # Jenkins pipeline configuration
│
├── index.html           # Application structure
│
├── index.css            # Application styling
│
├── index.js             # Application functionality
│
└── README.md            # Project documentation
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/omkarawaregithub/netflix-web-app.git

cd netflix-web-app
```

### 2️⃣ Prerequisites

Make sure the following tools and services are installed and configured:

- Git and GitHub
- Jenkins
- Docker Engine
- SonarQube Server
- Trivy
- Docker Hub Account
- Kubernetes (K3s)
- kubectl
- Ubuntu Linux

### 3️⃣ Jenkins Configuration

Configure Jenkins with the required plugins, tools, and credentials.

**Required configurations:**

- GitHub repository integration
- SonarQube server and authentication token
- Docker Hub credentials
- Trivy installation
- Kubernetes cluster access
- Email notification configuration

### 4️⃣ Create Jenkins Pipeline

1. Open the Jenkins Dashboard.
2. Create a new Pipeline job.
3. Configure the GitHub repository URL.
4. Select **Pipeline Script from SCM**.
5. Choose Git as the source control system.
6. Enter the repository URL.
7. Specify `Jenkinsfile` as the script path.
8. Save the configuration.

### 5️⃣ Execute the Pipeline

Click **Build Now** in Jenkins.

The pipeline will execute the configured stages automatically, from source code checkout to Kubernetes deployment and email notification.

---

## 🚀 Access the Deployed Application

After successful deployment, access the application using the Kubernetes node IP and configured NodePort.

```text
http://<K3S-NODE-IP>:30080
```

**Example:**

```text
http://192.168.1.100:30080
```

> **Note:** Ensure that the Kubernetes Service is configured with NodePort `30080` and the required network access is allowed.

---

## 🔐 Security Integration

Security is integrated into the CI/CD workflow using the following tools:

### 🔍 SonarQube
- Static code analysis.
- Identification of code quality issues.
- Improved code maintainability.

### 🛡️ Trivy
- Filesystem vulnerability scanning.
- Docker image vulnerability scanning.
- Identification of known vulnerabilities in supported packages and dependencies.

These integrations help identify potential security issues during the software delivery process.

---

## 📚 Learning Outcomes

Through this hands-on project, I gained practical experience in:

- Designing and implementing Jenkins CI/CD pipelines.
- Integrating GitHub with Jenkins.
- Implementing SonarQube code quality analysis.
- Performing vulnerability scanning using Trivy.
- Building and managing Docker images.
- Publishing container images to Docker Hub.
- Deploying applications using Kubernetes (K3s).
- Configuring automated email notifications.
- Working with Linux-based DevOps environments.

---

## 🔮 Future Enhancements

- [ ] Integrate AWS ECR as a container registry.
- [ ] Implement Prometheus and Grafana monitoring.
- [ ] Add automated application testing.
- [ ] Configure centralized logging.
- [ ] Implement Kubernetes autoscaling.
- [ ] Improve pipeline security and reporting.

---

## 👨‍💻 Author

**Omkar Aware**

*Aspiring DevOps / DevSecOps Engineer*

Passionate about Cloud Computing, CI/CD Automation, Linux, Docker, Kubernetes, and Infrastructure Automation.

<p align="left">
  <a href="https://github.com/omkarawaregithub">
    <img src="https://img.shields.io/badge/GitHub-Omkar%20Aware-black?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  ⭐ <b>If you find this project useful, consider giving it a star!</b>
</p>

<p align="center">
  <b>Built with ❤️ using DevOps & DevSecOps Best Practices</b>
</p>

