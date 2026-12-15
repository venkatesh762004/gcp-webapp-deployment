
# GCP Web Application Deployment

## Project Overview
Deployed a containerized web application on Google Cloud Platform using Docker and Nginx.

## Technologies Used
- Google Cloud Platform
- Compute Engine
- Ubuntu Linux
- Docker
- Nginx
- HTML and CSS
- Git and GitHub

## Architecture
User Browser → GCP External IP → Docker Container → Nginx → Web Application

## Deployment Steps
1. Created a web application using HTML and CSS.
2. Configured a GCP Compute Engine VM.
3. Installed Docker.
4. Created a Dockerfile.
5. Built a Docker image.
6. Deployed the application using a Docker container.
7. Exposed the application on port 80.
8. Verified application access.

## Docker Commands

Build Image:
```bash
docker build -t gcp-webapp:v2 .
```

Run Container:
```bash
docker run -d --name gcp-webapp-container -p 80:80 gcp-webapp:v2
```

Verify Container:
```bash
docker ps
```

Test Application:
```bash
curl http://localhost
```

## Outcome
Successfully deployed a Docker-based web application on GCP Compute Engine.
