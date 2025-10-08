# 🚀 DevOps Project: End-to-End Deployment of a Full-Stack Blogging Application

![Pipeline Demo](images/architecture.png)

### (Spring Boot Application Deployed on AWS using EKS, Terraform, Jenkins, SonarQube, Nexus, Trivy & Prometheus/Grafana)

---

## 🧭 Project Overview

This project showcases a **production-grade Full-Stack Blogging Application** built with **Spring Boot**, **Docker**, and **Kubernetes**, and automated with a complete **DevOps toolchain**.
The application supports CRUD operations for blog posts with a CI/CD pipeline that integrates continuous testing, security scanning, and monitoring.

---

## ✨ Features

* 📝 Create, Edit, and Delete Blog Posts
* ⚙️ RESTful API using Spring Boot (Java)
* 🥪 Static Code Analysis via **SonarQube**
* 🛡️ Image Vulnerability Scanning using **Trivy**
* 🧰 Automated Build, Test & Deploy Pipeline
* 🐳 Containerized using **Docker**
* ☸️ Deployed to **AWS EKS** (Elastic Kubernetes Service)
* 🧹 Infrastructure managed via **Terraform (IaC)**
* ⚡ Continuous Integration & Delivery with **Jenkins**
* 📦 Secure Artifact Management via **Nexus Repository**
* 📧 Email Notifications on Build Status
* 📊 Monitoring via **Prometheus**, **Node Exporter**, **Blackbox**, and **Grafana**

---

## 🏗️ Architecture Overview

| Component                | Purpose                      |
| ------------------------ | ---------------------------- |
| **Spring Boot App**      | Core backend application     |
| **Docker**               | Containerization             |
| **Kubernetes (EKS)**     | Container orchestration      |
| **Terraform**            | Infrastructure as Code       |
| **Jenkins**              | CI/CD automation             |
| **SonarQube**            | Code quality analysis        |
| **Trivy**                | Image vulnerability scanning |
| **Nexus**                | Artifact repository          |
| **Prometheus & Grafana** | Monitoring & visualization   |
| **Gmail SMTP**           | Jenkins email notification   |

---

## 🖥️ Application Screenshots

**Login Page**
![Login](images/login.png)

**Home Page**
![Home](images/dailyPost.png)

**Add Post Page**
![AddPost](images/addPost.png)

---

## ☁️ AWS Infrastructure

### Instances (7 EC2 Machines)

* Jenkins (t2.large, 30GB)
* SonarQube
* Nexus
* Monitoring (Prometheus + Grafana)
* Master Node
* 2 Worker Nodes

![AWS Setup](https://miro.medium.com/v2/resize\:fit:700/0*HiK2H1lqLBR0Fs8r.png)

---

## ⚙️ Infrastructure Setup with Terraform

### **1️⃣ AWS CLI Configuration**

```bash
aws configure
```

### **2️⃣ Install Terraform**

```bash
sudo apt install -y gnupg software-properties-common curl
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update
sudo apt install terraform -y
```

### **3️⃣ Provision EKS Cluster**

```bash
terraform init
terraform validate
terraform plan
terraform apply --auto-approve
```

### **4️⃣ Connect to Cluster**

```bash
aws eks --region ap-southeast-1 update-kubeconfig --name abrahimcse-cluster
kubectl get nodes
```

![EKS](https://miro.medium.com/v2/resize\:fit:700/0*iGVhn-oueNHapNHa.png)

---

## 🔐 RBAC Setup (Jenkins Service Account)

Namespace: `webapps`
ServiceAccount: `jenkins`
Role: `app-role` (manage deployments, services, pods, etc.)
RoleBinding: Binds role to service account
Docker Registry Secret: `regcred`

---

## 🤏 DevOps Tools Configuration

### 🥉 SonarQube Setup

```bash
docker run -d --name Sonar -p 9000:9000 sonarqube:lts-community
```

* Access: `http://<server_ip>:9000`
* Default credentials: admin / admin
* Generate token under **Administration → Security → Tokens**
* Create webhook to Jenkins: `http://<jenkins_ip>:8080/sonarqube-webhook/`

---

### 📦 Nexus Repository

```bash
docker run -d --name Nexus -p 8081:8081 sonatype/nexus3
```

* Access: `http://<server_ip>:8081`
* Default user: admin
* Configure `maven-releases` and `maven-snapshots`
* Add repositories in `pom.xml`

---

### ⚙️ Jenkins Installation

```bash
sudo apt install openjdk-17-jre-headless -y
wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | \
sudo tee /etc/apt/sources.list.d/jenkins.list
sudo apt update
sudo apt install jenkins -y
```

Access Jenkins at `http://<server_ip>:8080`

**Plugins Installed:**

* Docker, Docker Pipeline
* Kubernetes, Kubernetes CLI, Kubernetes Credentials
* SonarQube Scanner
* Prometheus Metrics
* Maven Integration

---

## 🔄 CI/CD Pipeline Flow

### **Pipeline Stages**

1. Checkout from GitHub
2. Compile & Unit Test
3. Static Code Analysis (SonarQube)
4. Quality Gate Validation
5. Trivy Vulnerability Scan
6. Build JAR File
7. Upload Artifact to Nexus
8. Build & Push Docker Image
9. Deploy to Kubernetes (AWS EKS)
10. Send Email Notifications

![Pipeline](https://miro.medium.com/v2/resize\:fit:700/0*BLOQKvQWc_cacpYd.png)

---

## 📧 Jenkins Email Notifications

Configure Gmail SMTP under:
`Manage Jenkins > Configure System`

| Setting     | Value              |
| ----------- | ------------------ |
| SMTP Server | smtp.gmail.com     |
| Port        | 465                |
| Use SSL     | ✅                  |
| Credentials | Gmail App Password |

---

## 📈 Monitoring and Alerting

**Tools Used:**

* **Prometheus** — Metrics collection
* **Grafana** — Visualization
* **Node Exporter** — Server metrics
* **Blackbox Exporter** — Endpoint monitoring

### **Dashboards**

* Blackbox Exporter → ID: `7587`
* Node Exporter → ID: `1860`

![Grafana](https://miro.medium.com/v2/resize\:fit:700/0*f5KkcOraPpDhe7mg.png)

---

## 🧾 Conclusion

This project demonstrates a **complete DevOps lifecycle** — from infrastructure provisioning with Terraform to automated CI/CD with Jenkins, code quality checks, container security scanning, and real-time monitoring with Prometheus and Grafana.

It’s an ideal example of **production-grade cloud-native DevOps automation** using open-source tools.

---

## 👨‍💻 Author

**Lilamani Khanal**
📍 DevOps Engineer

---

⭐ *If you found this helpful, don’t forget to star the repository!*
