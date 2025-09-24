# Docker for Cloud & DevOps Engineers

Welcome to the **Docker for Cloud & DevOps Engineers** repository!  
This repo covers everything you need to know about Docker to kickstart your career in Cloud Computing and DevOps.

---

## Why Docker?

- Containers package software and dependencies into a single unit.
- Portable across environments (Dev, Test, Prod).
- Enables microservices architecture.
- Simplifies deployment and scalability in cloud environments.

---

## Contents

- Docker Basics  
- Docker Architecture  
- Docker Commands  
- Docker Images and Containers  
- Dockerfile & Building Images  
- Docker Compose for Multi-container Apps  
- Docker Networking  
- Docker Volumes & Persistent Storage  
- Docker in CI/CD Pipelines  
- Docker Best Practices  
- Practice Projects  
- Useful Resources

---

## Getting Started

1. Install Docker:  
   - [Docker Installation Guide](https://docs.docker.com/get-docker/)

2. Follow each section below step-by-step.

---

## Docker Basics

Docker is a containerization platform that allows you to create, deploy, and run applications inside containers.

---

## Docker Architecture

- **Docker Client**: CLI tool to interact with Docker daemon.  
- **Docker Daemon**: Background service managing containers.  
- **Docker Images**: Read-only templates used to create containers.  
- **Docker Containers**: Running instances of Docker images.  
- **Docker Hub**: Public repository to share images.

---

## Essential Docker Commands

| Command               | Description                               |
|-----------------------|-------------------------------------------|
| `docker --version`    | Check Docker version                      |
| `docker pull <image>` | Download an image from Docker Hub        |
| `docker run <image>`  | Run a container from an image             |
| `docker ps`           | List running containers                   |
| `docker ps -a`        | List all containers (running & stopped)  |
| `docker stop <id>`    | Stop a running container                   |
| `docker rm <id>`      | Remove a container                         |
| `docker rmi <image>`  | Remove an image                            |
| `docker build .`      | Build image from Dockerfile                |
| `docker logs <id>`    | View logs of a container                   |

---

## Docker Images & Containers

- Images are built using **Dockerfile**, a text file with instructions.  
- Containers are launched from images, isolated from the host OS.  
- Images are immutable; containers are mutable and can be stopped, started, or deleted.

---

## Dockerfile Basics

Create a file named `Dockerfile` to define your image:

```dockerfile
# Use an official Python runtime as base image
FROM python:3.8-slim

# Set working directory inside container
WORKDIR /app

# Copy local files to container
COPY . /app

# Install dependencies
RUN pip install -r requirements.txt

# Command to run the application
CMD ["python", "app.py"]
# Docker.cloud-devop
