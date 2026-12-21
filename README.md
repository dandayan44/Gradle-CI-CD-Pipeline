# Gradle CI/CD Project

This is a project I built to practise Java, Gradle, Docker and GitHub Actions.

The goal was to build a small Java application and set up a CI/CD pipeline to automate testing, building and publishing a Docker image.

## Technologies

- Java 21
- Spring Boot
- Gradle
- Docker
- GitHub Actions
- Docker Hub

## Application

The application has two simple API endpoints:

- `GET /api/hello` – returns a welcome message.
- `GET /api/health` – checks if the application is running.

## Run the Application

Make sure Java 21 is installed, then run:

```bash
./gradlew bootRun
```

Open these URLs in your browser:

- `http://localhost:8080/api/hello`
- `http://localhost:8080/api/health`

## Run Tests

```bash
./gradlew test
```

## Build the JAR

```bash
./gradlew clean bootJar
```

The JAR file will be available in `build/libs`.

## Docker

Build the application and create a Docker image:

```bash
./gradlew bootJar
docker build -t gradle-cicd-app .
```

Run the container:

```bash
docker run -p 8080:8080 gradle-cicd-app
```

## CI/CD Pipeline

I used GitHub Actions to automate the build and test process.

- Tests run when I push code or open a pull request.
- A Docker image is built and pushed to Docker Hub when I push to the `main` or `master` branch.

To enable the Docker Hub publishing step, add these secrets in the GitHub repository settings:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

## What I Practised

- Building a Java application with Spring Boot.
- Managing dependencies and builds with Gradle.
- Creating and running Docker containers.
- Setting up a CI/CD pipeline with GitHub Actions.
- Publishing Docker images to Docker Hub.
To use the Docker Hub step, I need to add these GitHub repository secrets:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
