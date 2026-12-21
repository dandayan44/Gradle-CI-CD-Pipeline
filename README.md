# Gradle CI/CD Project

This is a small Java application that I use to practise Gradle, Docker and GitHub Actions.

## What I used

- Java 21
- Spring Boot
- Gradle
- Docker
- GitHub Actions
- Docker Hub

## What the application does

The app has two simple API endpoints:

- `GET /api/hello` – returns a welcome message.
- `GET /api/health` – returns the app status.

## Run the project

You need Java 21 installed.

```bash
./gradlew bootRun
```

Open these addresses in your browser:

- `http://localhost:8080/api/hello`
- `http://localhost:8080/api/health`

## Run the tests

```bash
./gradlew test
```

## Build the JAR

```bash
./gradlew clean bootJar
```

The JAR file will be created in `build/libs`.

## Build the Docker image

Run these commands from the project folder:

```bash
./gradlew bootJar
docker build -t gradle-cicd-app .
docker run -p 8080:8080 gradle-cicd-app
```

## CI/CD

GitHub Actions runs the tests and builds the application when I push code or open a pull request.

When I push to the `main` or `master` branch, the workflow also builds a Docker image and pushes it to Docker Hub.

To use the Docker Hub step, I need to add these GitHub repository secrets:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
