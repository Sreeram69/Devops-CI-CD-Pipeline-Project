# DevOps Intern Project – Cloud-Native CI/CD Pipeline on AWS

## 📌 Project Overview

This project demonstrates a real-world DevOps implementation on AWS, focusing on:

- AWS Cloud Infrastructure
- CI/CD Automation using Jenkins
- Docker Containerization
- Kubernetes Orchestration
- Monitoring & Debugging
- Linux Server Management
- Infrastructure as Code (Terraform)
- Automation using Bash scripting

The objective was to simulate a startup-style DevOps workflow where application deployments are fully automated, monitored, scalable, and reproducible.

---

## 🏗️ Project Architecture

The application is deployed using the following AWS-based infrastructure:

- **EC2 (Ubuntu Linux Server)**
  - Hosts Jenkins
  - Builds Docker images
  - Manages Kubernetes deployments

- **Amazon S3**
  - Terraform remote backend state storage

- **IAM**
  - Role-based access with least-privilege policies

- **Kubernetes Cluster**
  - Container orchestration
  - Rolling updates and scalability

- **Monitoring Stack**
  - Prometheus
  - Grafana dashboards with alerting

---

## 🔁 End-to-End CI/CD Workflow

1. Developer pushes code to GitHub
2. Jenkins pipeline automatically triggers via webhook
3. Application is built and tested
4. Docker image is created
5. Image is pushed to container registry
6. Kubernetes deployment is updated
7. Rolling update ensures zero downtime
8. Prometheus collects metrics
9. Grafana visualizes performance
10. Alerts trigger on threshold breaches

---

## ⚙️ Infrastructure as Code (Terraform)

Terraform provisions:

- EC2 instances
- Security groups
- IAM roles
- S3 backend for remote state

### Benefits:
- Reproducible infrastructure
- Version-controlled cloud resources
- Easy environment recreation

---

## 🐳 Docker Implementation

- Application containerized using Docker
- Optimized Dockerfile
- Versioned images for rollback
- Ensures consistent deployment across environments

---

## ☸️ Kubernetes Deployment

- Deployment and Service YAML configurations
- Rolling updates enabled
- Replica scaling supported
- High availability ensured
- Exposed via LoadBalancer/NodePort

---

## 📊 Monitoring & Debugging

Integrated monitoring using:

### Prometheus
- Collects container and node metrics
- Monitors CPU, memory, and pod health

### Grafana
- Real-time dashboards
- Alert configuration for:
  - High CPU usage
  - Pod crashes
  - Resource exhaustion

### Troubleshooting Tools Used
- `kubectl logs`
- `kubectl describe`
- `systemctl`
- `journalctl`

---

## 🖥️ Linux & Automation

- Jenkins configured on Ubuntu Linux
- Bash scripts written to:
  - Automate Docker cleanup
  - Verify deployments
  - Monitor logs
  - Restart failed services
- Manual tasks reduced through scripting automation

---

## 🚀 DevOps Practices Demonstrated

- CI/CD Pipeline as Code (Jenkinsfile)
- Infrastructure as Code (Terraform)
- Containerized Application Deployment
- Kubernetes Orchestration
- Monitoring & Alerting
- Rolling Updates with Zero Downtime
- Linux Server Administration
- Automation of repetitive tasks
- Debugging production-like issues

---

## 🧰 Tech Stack

- AWS (EC2, S3, IAM)
- Docker
- Kubernetes
- Jenkins
- Terraform
- Git & GitHub
- Linux (Ubuntu)
- Bash Scripting
- Prometheus
- Grafana

---

## 📈 Learning Outcomes

- Built real CI/CD pipelines beyond tutorials
- Gained hands-on AWS cloud experience
- Practiced container lifecycle management
- Improved debugging and monitoring skills
- Automated infrastructure and deployment workflows

---

## 🔮 Future Improvements

- Deploy using AWS EKS
- Add Helm charts
- Implement centralized logging (ELK Stack)
- Integrate security scanning (Trivy)
- Full cluster automation

## ✅ Conclusion

This project showcases a **real-world DevOps CI/CD pipeline** using industry-standard tools.  
It demonstrates best practices in automation, scalability, cloud deployment, and Kubernetes orchestration—making it ideal for **learning, interviews, and production-ready pipelines**.
