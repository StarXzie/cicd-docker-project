# CI/CD Pipeline with GitHub Actions and Docker

Extends my earlier CI/CD task with Docker Compose and local deployment.

## Pipeline
Push to main -> run tests -> build image -> push to Docker Hub -> pull and run locally

## Docker image
https://hub.docker.com/r/starzie/cicd-docker-project

## Run it
```
docker compose pull
docker compose up -d
```
Open http://localhost:3000

## Screenshots
![Actions](screenshots/actions.png)
![Docker Hub](screenshots/dockerhub.png)
![Compose](screenshots/compose.png)
![App](screenshots/app.png)