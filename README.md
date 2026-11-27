# Containerized Flask Application (AWS ECS Ready)

A lightweight Python Flask web application containerized with Docker using a slim Python 3.11 base image and optimized layer caching.

## Tech Stack
- **Application:** Python 3.11, Flask 3.1.1
- **Containerization:** Docker (`python:3.11-slim`)
- **Target Cloud Platform:** Amazon ECR & Amazon ECS

## Run Locally with Docker
```bash
# Build the Docker image
docker build -t flask-app .

# Run the container
docker run -d -p 5000:5000 --name flask-container flask-app
```
