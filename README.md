# 🧩 Containerized Multi-Tier Application Deployment using Docker

![System Overview](docs/system-architecture.png)  
*(Visualizing the stack: Web UI ↔ REST API ↔ Database)*  

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Build](https://img.shields.io/badge/build-success-brightgreen.svg)](https://github.com/your/repo/actions)
[![Docker](https://img.shields.io/badge/docker-ready-2496ED.svg)](https://www.docker.com/)
[![OpenJDK](https://img.shields.io/badge/OpenJDK-17-orange.svg)](https://openjdk.org/)
[![Node](https://img.shields.io/badge/Node.js-24.x-green.svg)](https://nodejs.org/)

> **Goal:** Build and deploy a fully containerized **3-tier web application** (Frontend, Backend, Database) using Docker — easily portable to AWS EC2 or any Docker host.

---

## 🧠 Key Features

- 🔧 **Full stack isolation** — each layer runs independently via Docker containers  
- ⚙️ **Zero manual setup** — no local dependencies required  
- 🌍 **Cloud ready** — optimized for EC2 or on-prem Docker hosts  
- 🔐 **Secure by design** — no secrets in source control  
- 🚀 **Instant demo** — build and deploy in under 10 minutes  
- 💼 **Ideal for DevOps learning, portfolio, or project showcase**

---

## 📘 Table of Contents

- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [Environment Setup](#environment-setup)
- [Deployment Workflow](#deployment-workflow)
- [Inter-Container Networking](#inter-container-networking)
- [Security Guidelines](#security-guidelines)
- [Debugging & Logs](#debugging--logs)
- [License & Credits](#license--credits)

---

## 🧩 Architecture Overview
```bash
```text
 Web UI (React / Node.js)
        │
        ▼
 Backend REST API (Spring Boot / Java)
        │
        ▼
 Database (MariaDB / MySQL)

 [All services containerized and deployed with Docker]
📁 Visual diagram available at: docs/system-architecture.png

⚙️ Technology Stack
Layer	Technology	Purpose
Frontend	Node.js 24.x	Builds and serves static web UI
Backend	Java 17 (Spring Boot)	Handles API requests and CRUD logic
Database	MariaDB (MySQL)	Persistent data storage
Containerization	Docker	Service isolation and orchestration

🚀 Environment Setup
Run these commands on your AWS EC2 instance or any system with Docker installed.
```
```bash
1️⃣ Clone the Repository
git clone https://github.com/your-username/ModernApp-Dockerized.git
cd ModernApp-Dockerized
```

```bash
2️⃣ Launch Database Container
docker run -d \
  --name app-db \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=securepass \
  mariadb:latest

```

```bash
3️⃣ Build & Run Backend Service
cd backend
docker build -t api-service .
docker run -d --name api-service -p 8080:8080 api-service
```

```bash
4️⃣ Build & Run Frontend
cd ../frontend
docker build -t web-ui .
docker run -d --name web-ui -p 80:80 web-ui
```

```bash
🌐 Access Application:
Visit → http://<EC2_PUBLIC_IP>
```

```bash
⚒️ Deployment Workflow 
Step 1: Initialize Database
docker exec -it app-db bash
mysql -u root -p
CREATE DATABASE demo_app;
```

```bash
# Credentials
DB_USER=root
DB_PASS=securepass
DB_NAME=demo_app
DB_HOST=app-db
DB_PORT=3306
```

Step 2: Backend Configuration
application.properties

```bash
spring.datasource.url=jdbc:mysql://app-db:3306/demo_app
spring.datasource.username=root
spring.datasource.password=securepass
```
Backend Dockerfile
```bash
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

FROM openjdk:17-jdk-slim
COPY --from=build /app/target/*.jar /app/app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

Step 3: Frontend Configuration
Create .env file:
```bash
REACT_APP_API_URL=http://<EC2_PUBLIC_IP>:8080
```


Frontend Dockerfile
```bash
dockerfile
Copy code
FROM node:24-alpine AS build
WORKDIR /usr/src/app
COPY . .
RUN npm install && npm run build

FROM nginx:alpine
COPY --from=build /usr/src/app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

🌐 Inter-Container Networking
To enable internal communication via container names, create a shared Docker network.

```bash
docker network create app-tier-net

docker run -d --name app-db --network app-tier-net \
  -e MYSQL_ROOT_PASSWORD=securepass mariadb

docker run -d --name api-service --network app-tier-net \
  -p 8080:8080 api-service

docker run -d --name web-ui --network app-tier-net \
  -p 80:80 web-ui
📘 The backend connects to the DB using host: app-db.
```


🔒 Security Guidelines
```bash
# Always exclude credentials & environment files
.gitignore:
.env
backend/src/main/resources/application.properties
```

```bash
# Use secure secrets management for production
- AWS Secrets Manager or Docker Secrets recommended
```

```bash
# Best practices:
- Do not expose port 3306 publicly
- Rotate credentials frequently
- Stop demo EC2 instances when not in use
```

```bash
🧩 Debugging & Logs
```bash
# List running containers
docker ps

# Container logs
docker logs <container_name>

# Access shell
docker exec -it <container_name> /bin/bash

# Inspect container IP
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_name>
```
