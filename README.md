# Flask CI/CD Pipeline (GitHub Actions + Docker)

![CI/CD](https://github.com/Meghana2002-dev/flask-cicd-pipeline/actions/workflows/ci.yml/badge.svg)

Elevate Labs DevOps Internship, Project 4: CI/CD Pipeline with GitHub Actions & Docker.

## What it does
Every push to `main` automatically tests the Flask app, builds a Docker image, and pushes it to Docker Hub.

## Tools used
Python/Flask, pytest, Docker, Docker Compose, GitHub Actions, Docker Hub

## Pipeline flow
Push code → GitHub Actions runs tests → builds Docker image → pushes to Docker Hub → pull and run anywhere

## Docker image
https://hub.docker.com/r/meghana1516/flask-cicd-pipeline

## Run it locally
```bash
docker pull meghana1516/flask-cicd-pipeline:latest
docker run -p 5000:5000 meghana1516/flask-cicd-pipeline:latest
```
Then open http://localhost:5000

## Project files
- app.py: Flask application
- test_app.py: tests
- Dockerfile, docker-compose.yml: containerization
- .github/workflows/ci.yml: CI/CD pipeline

## Screenshots
![Pipeline run](screenshots/actions.png)
![App running](screenshots/app.png)
