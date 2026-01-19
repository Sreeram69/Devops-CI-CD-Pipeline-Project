# DevOps CI/CD Pipeline Project

## 📌 Project Overview

This project demonstrates a **complete end-to-end CI/CD pipeline** for a Java application using modern **DevOps tools and practices**.  
It covers **continuous integration, containerization, infrastructure automation, and Kubernetes orchestration** on **Microsoft Azure**.

The project is divided into **two major sections**:

1. **CI/CD Pipeline using Git, Jenkins, Maven, Docker, Tomcat, and Ansible**
2. **CI/CD Pipeline with Kubernetes using Azure AKS, Jenkins, Terraform, and Ansible**

---

## 🏗️ Project Architecture

The CI/CD pipeline is deployed across multiple Azure virtual machines and services:

- **VM 1 – Jenkins Server**
  - CI/CD orchestration
  - Configured using Terraform

- **VM 2 – Docker Host**
  - Builds and runs Docker containers
  - Hosts the Tomcat application container

- **VM 3 – Ansible Host**
  - Configuration management
  - Automated deployments

- **Azure Kubernetes Service (AKS)**
  - Container orchestration
  - Rolling updates and scalability

---

## 🖼️ Project Screenshots

### 🛠️ CI/CD Setup
![Setup](Images/Setup.png)

### 💻 Application Output
![HTML](Images/HTML.png)

### ⚙️ XML Configuration
![XML](Images/XML.png)

---

## 🔹 Section 1: CI/CD Pipeline Using Git, Jenkins, Maven, Docker, and Ansible

### 🔁 Pipeline Workflow

1. Developer pushes code to GitHub
2. Jenkins automatically triggers the pipeline
3. Maven builds the Java application
4. Docker builds the Tomcat image
5. Jenkins deploys the container
6. Ansible automates deployments

---

### 🧩 Jenkins Configuration

- Jenkins installed on an Azure VM
- Required tools configured in **Global Tool Configuration**:
  - JDK 11
  - Maven
  - Docker
  - kubectl
- Jenkins integrated with GitHub using:
  - Webhooks or Poll SCM
- Pipeline implemented using **Declarative Jenkinsfile**

---

### ⚙️ Jenkins Pipeline Stages

1. **Checkout Source Code**
   - Pulls the latest code from GitHub

2. **Build Java Application**
   - Maven compiles and packages the application

3. **Build Docker Image**
   - Creates Docker image with Tomcat and application

4. **Deploy Container**
   - Runs container on Docker host

5. **Ansible Automation**
   - Manages deployment and updates across environments

---

## 🔹 Section 2: CI/CD Pipeline with Kubernetes Using Azure AKS

### 🌍 Infrastructure Provisioning (Terraform)

Terraform is used to provision:
- Jenkins Virtual Machine
- Azure Kubernetes Service (AKS)
- Networking and resource groups

---

### ☸️ Kubernetes Deployment

- Kubernetes deployment and service YAML files
- Application deployed as pods inside AKS
- Exposed using Kubernetes services
- Supports **rolling updates** for zero downtime

---

### 🤖 Jenkins + Kubernetes + Ansible Flow

1. Terraform provisions infrastructure
2. Jenkins builds Java application
3. Docker image is created and pushed to registry
4. Jenkins triggers Ansible playbooks
5. Ansible deploys application to AKS
6. Kubernetes manages scaling and availability

---

## 🚀 Project Features

- ✔️ End-to-end CI/CD automation
- ✔️ Pipeline as Code (Jenkinsfile)
- ✔️ Infrastructure as Code (Terraform)
- ✔️ Configuration Management (Ansible)
- ✔️ Docker containerization
- ✔️ Kubernetes orchestration (AKS)
- ✔️ Rolling updates without downtime
- ✔️ Scalable and cloud-native architecture

---

## 🧰 Technologies Used

- **Version Control:** Git, GitHub
- **CI/CD:** Jenkins, Maven
- **Containerization:** Docker, Docker Hub
- **Orchestration:** Kubernetes (Azure AKS)
- **Configuration Management:** Ansible
- **Infrastructure as Code:** Terraform
- **Web Server:** Apache Tomcat
- **Cloud Platform:** Microsoft Azure

---

## 🔮 Future Enhancements

- Add monitoring using **Prometheus and Grafana**
- Implement centralized logging (ELK Stack)
- Introduce **Helm charts** for Kubernetes
- Multi-cloud support (AWS & GCP)
- Add security scanning and DevSecOps practices

---

## ✅ Conclusion

This project showcases a **real-world DevOps CI/CD pipeline** using industry-standard tools.  
It demonstrates best practices in automation, scalability, cloud deployment, and Kubernetes orchestration—making it ideal for **learning, interviews, and production-ready pipelines**.
