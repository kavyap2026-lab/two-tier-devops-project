# 🚀 Two-Tier DevOps Application — AWS EC2 + Docker + Jenkins CI/CD

> A production-style, end-to-end DevOps project demonstrating containerised application deployment, automated CI/CD pipelines, reverse proxy configuration, and cloud infrastructure management on AWS.

---

## 📌 Project Overview

This project simulates a real-world DevOps workflow — from writing application code to deploying it on cloud infrastructure with full automation. It covers containerisation, orchestration, CI/CD pipelines, secure networking, and cloud monitoring.

| Layer | Technology |
|---|---|
| **Frontend** | Nginx (reverse proxy + static serving) |
| **Backend** | Python Flask REST API |
| **Database** | MySQL |
| **Containerisation** | Docker + Docker Compose |
| **CI/CD** | Jenkins + GitHub Webhooks |
| **Cloud** | AWS EC2 |
| **Security** | SSL/TLS (HTTPS), Security Groups, IAM |
| **Monitoring** | AWS CloudWatch |

---

## 🏗️ Architecture Diagram

```
                        ┌─────────────────────────────────┐
                        │         AWS EC2 Instance         │
                        │                                  │
  Browser / Client      │  ┌──────────┐   ┌────────────┐  │
  ────────────────► :80 │  │  Nginx   │──►│   Flask    │  │
  (HTTP/HTTPS)          │  │ (Proxy)  │   │  Backend   │  │
                        │  └──────────┘   └─────┬──────┘  │
                        │                        │         │
                        │                  ┌─────▼──────┐  │
                        │                  │   MySQL    │  │
                        │                  │  Database  │  │
                        │                  └────────────┘  │
                        └─────────────────────────────────┘
                                    ▲
                                    │  Jenkins CI/CD
                              ┌─────┴──────┐
                              │   GitHub   │
                              │  (Webhook) │
                              └────────────┘
```

---

## ⚙️ CI/CD Pipeline Flow

```
Developer pushes code to GitHub
        │
        ▼
GitHub Webhook triggers Jenkins
        │
        ▼
Jenkins pulls latest code
        │
        ▼
Docker builds fresh images (backend + frontend)
        │
        ▼
Docker Compose tears down old containers
        │
        ▼
New containers deployed automatically
        │
        ▼
CloudWatch monitors live application health
```

---

## 🛠️ What This Project Demonstrates

- **Docker & Docker Compose** — multi-container application lifecycle management
- **Jenkins CI/CD** — automated pipeline triggered by GitHub webhook on every push
- **Nginx Reverse Proxy** — routes traffic from port 80 to the Flask backend, handles SSL termination
- **SSL/TLS (HTTPS)** — secure traffic configuration validated with browser and `curl`
- **AWS EC2 Deployment** — cloud provisioning, SSH access, security group configuration
- **CloudWatch Monitoring** — container performance dashboards and anomaly detection
- **Incident Diagnosis** — resolved real deployment issues: port misconfigurations, Docker permission errors, backend connectivity failures

---

## 🚀 How to Run Locally

### Prerequisites
- Docker & Docker Compose installed
- Git

### Steps

```bash
# Clone the repo
git clone https://github.com/kavyap2026-lab/two-tier-devops-project.git
cd two-tier-devops-project

# Start all services
docker-compose up --build

# Access the app
# Frontend → http://localhost:80
# Backend API → http://localhost:5000
```

### Stop services
```bash
docker-compose down
```

---

## ☁️ AWS Deployment Steps

1. Launch an EC2 instance (Amazon Linux 2 / Ubuntu) with ports 22, 80, 443, 5000 open in Security Group
2. SSH into the instance and install Docker + Docker Compose
3. Clone this repo and run `docker-compose up --build -d`
4. Configure Nginx for HTTPS with your domain or EC2 public IP
5. Set up CloudWatch agent for container monitoring

---

## 🔁 Jenkins CI/CD Setup

1. Install Jenkins on EC2 (or a separate instance)
2. Install required plugins: Git, Docker Pipeline, GitHub Integration
3. Create a new Pipeline job pointing to this repo
4. Add a GitHub Webhook: `http://<jenkins-ip>:8080/github-webhook/`
5. Every push to `main` triggers an automated build and redeploy

---

## 📊 Monitoring

- CloudWatch dashboards track CPU, memory, and container health
- Alerts configured to notify on anomalies or service failures
- Log groups capture application and system logs for root cause analysis

---

## 🐛 Challenges Solved

| Problem | Root Cause | Fix |
|---|---|---|
| Frontend couldn't reach backend | Nginx proxy_pass pointed to wrong container hostname | Updated `nginx.conf` to use Docker service name |
| Jenkins build failing | Docker socket permission denied | Added Jenkins user to Docker group |
| HTTP showing insecure warning | SSL cert not bound to Nginx server block | Reconfigured SSL block and reloaded Nginx |
| MySQL connection refused | Flask app starting before DB was ready | Added `depends_on` + retry logic in Flask |

---

## 📁 Project Structure

```
two-tier-devops-project/
├── backend/
│   ├── app.py              # Flask REST API
│   ├── Dockerfile          # Backend container definition
│   └── requirements.txt    # Python dependencies
├── frontend/
│   ├── index.html          # Frontend UI
│   ├── nginx.conf          # Nginx reverse proxy config
│   └── Dockerfile          # Frontend container definition
├── docker-compose.yml      # Multi-container orchestration
├── Jenkinsfile             # CI/CD pipeline definition (coming soon)
└── README.md
```

---

## 👩‍💻 Author

**Kavya P** — Junior DevOps & Cloud Engineer  
📧 kavyap2026@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/kavya-parameshwara)  

---

## 🏷️ Tags

`AWS` `EC2` `Docker` `Docker-Compose` `Jenkins` `CI/CD` `Flask` `MySQL` `Nginx` `DevOps` `CloudWatch` `Linux` `Python` `Cloud-Infrastructure`
