# Algonquin Pet Store — Containerized Microservices on Azure VM

> **Course:** CST8915 — Cloud-Native Development | Algonquin College, Ottawa  
> **Author:** Divyang Lodariya  
> **Docker Hub:** [divyang25](https://hub.docker.com/u/divyang25)  
> **Video Walkthrough:** [YouTube — @divyanglodariya](https://youtube.com/@divyanglodariya)

---

## Overview

Containerization of the **Algonquin Pet Store** — a multi-service e-commerce application — using Docker and Docker Compose, deployed on an Azure VM. Each service runs in its own container, communicates over a shared Docker network, and is independently deployable.

This project demonstrates real-world containerization skills: writing Dockerfiles, composing multi-service environments, debugging build-time issues, pushing to a container registry, and running the full stack on a cloud VM.

---

## Application Architecture

```
                        ┌─────────────────────────────────────────┐
                        │           Azure VM (Ubuntu)              │
                        │                                          │
  Browser               │  ┌────────────────┐                     │
     │                  │  │  Vue.js Store  │  Port 8080          │
     │──── HTTP ────────│──│  (Frontend)    │                     │
                        │  └───────┬────────┘                     │
                        │          │ HTTP API calls                │
                        │  ┌───────▼────────┐  ┌───────────────┐ │
                        │  │  Node.js API   │  │  AI Service   │ │
                        │  │  (Store API)   │  │  (Python)     │ │
                        │  └───────┬────────┘  └───────┬───────┘ │
                        │          │                    │         │
                        │  ┌───────▼────────────────────▼──────┐ │
                        │  │         RabbitMQ Message Broker    │ │
                        │  │    (async event communication)     │ │
                        │  └────────────────────────────────────┘ │
                        │                                          │
                        └─────────────────────────────────────────┘
```

---

## Services

| Service | Technology | Port | Description |
|---|---|---|---|
| `store-front` | Vue.js | 8080 | Customer-facing storefront UI |
| `store-admin` | Vue.js | 8081 | Admin management interface |
| `order-service` | Node.js | 3000 | Handles order creation and management |
| `product-service` | Node.js | 3002 | Product catalog management |
| `makeline-service` | Node.js | 3001 | Processes orders from the queue |
| `ai-service` | Python (FastAPI) | 5001 | AI-powered product descriptions |
| `rabbitmq` | RabbitMQ | 5672 / 15672 | Message broker for async service communication |

---

## Why Containerization?

Before Docker, deploying this app meant:
- Installing Node.js, Python, RabbitMQ separately on the VM
- Managing version conflicts between services
- "Works on my machine" problems when moving between environments

With Docker Compose:
- Each service has its own isolated environment
- One command starts the entire stack: `docker compose up`
- Same `docker-compose.yml` runs on any machine or cloud VM
- Services communicate over a defined Docker network — no exposed ports between them unless explicitly configured

---

## Key Files

### docker-compose.yml (structure)
```yaml
version: '3.8'

services:
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"  # Management UI
    networks:
      - petstore-network

  order-service:
    build: ./order-service
    ports:
      - "3000:3000"
    environment:
      - RABBITMQ_URL=amqp://rabbitmq
    depends_on:
      - rabbitmq
    networks:
      - petstore-network

  store-front:
    build: ./store-front
    ports:
      - "8080:8080"
    environment:
      - VUE_APP_ORDER_SERVICE_URL=http://localhost:3000
    networks:
      - petstore-network

  # ... other services

networks:
  petstore-network:
    driver: bridge
```

### Dockerfile pattern (Node.js services)
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

---

## Bug I Debugged — Vue.js Build-Time Environment Variables

**Problem:** The Vue.js frontend was not picking up the backend service URLs — it was still pointing to `localhost` even after setting environment variables in Docker Compose.

**Root cause:** Vue.js (Vite/webpack) bakes environment variables into the JavaScript bundle **at build time**, not at runtime. Setting `environment:` in Docker Compose only works for runtime — the container was already built with hardcoded `localhost` references.

**Fix:** Pass environment variables as **build arguments** in the Dockerfile:
```dockerfile
ARG VUE_APP_ORDER_SERVICE_URL
ENV VUE_APP_ORDER_SERVICE_URL=$ARG
RUN npm run build   # ← Variables are now baked in at build time
```

And in `docker-compose.yml`:
```yaml
store-front:
  build:
    context: ./store-front
    args:
      VUE_APP_ORDER_SERVICE_URL: http://<VM_PUBLIC_IP>:3000
```

**Lesson:** Know the difference between build-time and runtime variables in frontend frameworks. This is a real production gotcha.

---

## Deployment on Azure VM

```bash
# 1. SSH into Azure VM
ssh azureuser@<VM_PUBLIC_IP>

# 2. Install Docker + Compose
sudo apt update && sudo apt install docker.io docker-compose -y
sudo usermod -aG docker $USER

# 3. Clone repo and start
git clone https://github.com/Divyang-Lodariya/<repo-name>
cd algonquin-pet-store
docker compose up -d

# 4. Verify all containers running
docker compose ps
```

---

## Docker Hub Images

All images pushed to Docker Hub under [divyang25](https://hub.docker.com/u/divyang25):

```bash
docker pull divyang25/store-front:latest
docker pull divyang25/order-service:latest
docker pull divyang25/ai-service:latest
# etc.
```

---

## Azure VM Configuration

- **OS:** Ubuntu 22.04 LTS
- **Size:** Standard B2s
- **NSG Rules configured:**
  - Port 8080 (store-front) — inbound allow
  - Port 8081 (store-admin) — inbound allow
  - Port 15672 (RabbitMQ UI) — inbound allow (restricted)
  - Port 22 (SSH) — inbound allow (restricted to my IP)

---

## What I Would Add for Production

- **Azure Container Registry (ACR)** instead of Docker Hub for private image storage
- **Azure Kubernetes Service (AKS)** for orchestration — Docker Compose is for local/dev; Kubernetes handles production at scale
- **Health checks** in each Dockerfile so Compose restarts unhealthy services automatically
- **Azure Monitor + Container Insights** for observability
- **Secrets management** — move RabbitMQ credentials to Azure Key Vault or Docker secrets

---

## Tech Stack

`Docker` `Docker Compose` `Vue.js` `Node.js` `Python (FastAPI)` `RabbitMQ` `Azure VM` `Ubuntu` `NSG` `Docker Hub`

---

## Author

**Divyang Lodariya**  
Cloud Development & Operations — Algonquin College, Ottawa  
[LinkedIn](https://linkedin.com/in/divyang-lodariya) | [YouTube](https://youtube.com/@divyanglodariya) | [GitHub](https://github.com/Divyang-Lodariya)
