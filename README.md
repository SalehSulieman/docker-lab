# Docker & Containerization Lab — Flask Demo App

A foundational DevOps project demonstrating containerization using Docker and Docker Compose with a lightweight Flask application.

---

## Overview

This lab introduces practical containerization.  
You package a Python Flask app into a Docker image, run it as an isolated container, and orchestrate it reproducibly using Docker Compose.  
The goal is to build confidence with images, containers, port mapping, and multi-service orchestration — core skills preceding Kubernetes and production deployments.

---

## Workflow Summary

| Step | Description |
|------|-------------|
| Build Image | Docker builds the Flask app into an isolated container image using the provided `Dockerfile`. |
| Run Container | The app runs inside a container exposed on port **5000**, validating isolation and port forwarding. |
| Compose Orchestration | Docker Compose manages service definition, ports, restart policy, and repeatable launches. |
| Test Response | Hitting `http://localhost:5000` returns response text from inside the container, verifying a successful deployment. |

---

## Repository Structure

docker-lab/
│
├─ app/
│ └─ app.py # Minimal Flask application
│
├─ Dockerfile # Build instructions for the Flask image
├─ docker-compose.yml # Service orchestration (port 5000 → 5000)
└─ README.md # Documentation

---

## YAML

```yaml
version: "3.9"

services:
  web:
    build: .
    image: flask-docker-lab
    container_name: flask-compose-lab
    ports:
      - "5000:5000"
    restart: unless-stopped
```

---

## Run container directly

docker run -d --name flask-lab -p 5000:5000 flask-docker-lab

---

## Orchestrate with Docker Compose

docker compose up -d

---

## Verify output

curl http://127.0.0.1:5000

---

## Expected result: Week 4 Docker Lab: Flask app running inside a container.

---

## Technologies Used

Docker Engine

Docker Compose

Python 3 & Flask

Ubuntu Linux environment

---

## Why This Matters

Containerizing applications ensures portability, consistent environments, and reliable deployments — foundational DevOps principles required for CI/CD, microservices, and cloud orchestration.
This lab builds the baseline container skills necessary before moving into Kubernetes and automated deployment pipelines.

---

## Author

Saleh Sulieman — Computer Engineering Student @ Ostim Teknik University
