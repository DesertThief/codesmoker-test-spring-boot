# CodeSmoker Test - Spring Boot

A Spring Boot application built with Maven for testing CodeSmoker builds.

## Features

- Health check endpoint via Spring Actuator
- REST API for items CRUD
- Maven build system

## Requirements

- Java 21+
- Maven 3.9+

## Building

```bash
mvn clean package
```

## Running

```bash
java -jar target/codesmoker-test-0.0.1-SNAPSHOT.jar
```

Or with Maven:

```bash
mvn spring-boot:run
```

The server will start on `http://localhost:8080`.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Welcome message |
| GET | `/actuator/health` | Spring Actuator health check |
| GET | `/api/items` | List all items |
| POST | `/api/items` | Create new item |
| GET | `/api/items/{id}` | Get item by ID |

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVER_PORT` | 8080 | Server port |
