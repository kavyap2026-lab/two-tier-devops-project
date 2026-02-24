# Two-Tier Dockerized Application on AWS EC2

## 📌 Project Overview
This project demonstrates a two-tier web application deployed on AWS EC2 using Docker.

Frontend: Nginx  
Backend: Flask (Python)  
Containerization: Docker  
Orchestration: Docker Compose  

---

## 🏗 Architecture

Browser → EC2 Public IP → 
Port 80 → Frontend (Nginx)  
Port 5000 → Backend (Flask)

---

## 🚀 How to Run

### Using Docker Compose
docker-compose up --build

### Or Manually
docker build -t backend ./backend
docker build -t frontend ./frontend

docker run -d -p 5000:5000 backend
docker run -d -p 80:80 frontend

---

## 🛠 Technologies Used
- AWS EC2
- Docker
- Docker Compose
- Python Flask
- Nginx
- Linux

---

## 👩‍💻 Author
Kavya P
=======
# two-tier-devops-project
End-to-End Two Tier Web Application with Docker, MySQL, Jenkins CI/CD &amp; AWS ECS
>>>>>>> f7759a1d625351ff5265a4b3116226bf5db28eb9
