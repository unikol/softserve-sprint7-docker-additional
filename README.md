# SoftServe Sprint 7 — Docker Additional Task

This repository contains the completed **Additional Task** for **Sprint 7: Docker**.

The goal of the task was to deploy, install, and configure a REST API application using Docker, connect it to a React frontend, and validate the backend with Postman.

## Architecture

The solution consists of two application components:

- **Frontend:** React
- **Backend:** Java 17 / Spring Boot 3
- **Database:** embedded H2 database
- **Frontend web server:** Nginx
- **Container orchestration:** Docker Compose

```text
Browser
   |
   v
localhost:3000
   |
   v
Nginx
   |
   v
React frontend
   |
   | REST API
   v
localhost:8080
   |
   v
Spring Boot backend
   |
   v
H2 database
```

## Repository Structure

```text
.
├── dof-java/
│   ├── Dockerfile
│   ├── pom.xml
│   ├── mvnw
│   └── src/
├── dof-react/
│   ├── Dockerfile
│   ├── package.json
│   ├── public/
│   └── src/
├── docker-compose.yml
└── README.md
```

## Docker Implementation

### Backend

The Java backend uses a **multi-stage Docker build**:

1. A JDK 17 image is used to build the Spring Boot application with Maven Wrapper.
2. The generated JAR file is copied into a smaller JRE 17 runtime image.
3. The application is exposed on port `8080`.

The backend provides:

- Spring Boot REST API
- Spring Boot Actuator health endpoint
- Swagger UI
- H2 embedded database

### Frontend

The React frontend also uses a **multi-stage Docker build**:

1. Node.js is used to install dependencies and create a production build.
2. The generated static files are copied into an Nginx image.
3. Nginx serves the frontend on container port `80`.
4. Docker Compose publishes it on host port `3000`.

This follows a production-style pattern where Node.js is needed only during the build stage, while Nginx serves the final static frontend files.

## Docker Compose

Docker Compose starts both services together:

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:8080`

The H2 database data is stored in a Docker named volume so that it can persist when the backend container is recreated.

## Build and Run

From the repository root:

```bash
docker compose build
```

Start the stack:

```bash
docker compose up -d
```

Check the containers:

```bash
docker compose ps
```

Expected services:

```text
backend
frontend
```

## Verification

### Backend Health Check

```bash
curl http://localhost:8080/actuator/health
```

Expected response:

```json
{"status":"UP"}
```

### REST API

Get all products:

```bash
curl http://localhost:8080/products
```

Initial products include:

- Sugar
- Salt
- Bread
- Butter
- Milk

### Frontend

Check Nginx:

```bash
curl -I http://localhost:3000
```

Expected result:

```text
HTTP/1.1 200 OK
Server: nginx
```

Open the application in a browser:

```text
http://localhost:3000
```

The React application displays products received from the Spring Boot backend and supports CRUD operations.

## Postman REST API Testing

The server-side application was tested with Postman.

### Get all products

```http
GET http://localhost:8080/products
```

### Get one product

```http
GET http://localhost:8080/products/1
```

### Create a product

```http
POST http://localhost:8080/products
Content-Type: application/json
```

Example body:

```json
{
  "name": "Docker Product",
  "price": 100.50
}
```

### Update a product

```http
PATCH http://localhost:8080/products/{id}
Content-Type: application/json
```

Example body:

```json
{
  "name": "Updated Docker Product",
  "price": 150.25
}
```

### Delete a product

```http
DELETE http://localhost:8080/products/{id}
```

The created and updated product was also successfully displayed in the React frontend, confirming frontend-to-backend integration.

## Troubleshooting Notes

### Maven Wrapper and CRLF

During the first Docker build, the backend failed with:

```text
/bin/sh: 1: ./mvnw: not found
```

The Maven Wrapper had Windows CRLF line endings. The Dockerfile converts them to Unix LF before execution:

```dockerfile
RUN sed -i 's/\r$//' mvnw \
    && chmod +x mvnw \
    && ./mvnw clean package -DskipTests
```

### Port 8080 Conflict

Port `8080` was already used locally by Jenkins, which caused Docker to fail with a bind error.

The issue was resolved by temporarily stopping Jenkins and restarting the Docker Compose stack.

## Cleanup

Stop and remove the containers and network:

```bash
docker compose down
```

To also remove the persistent H2 volume:

```bash
docker compose down -v
```

## Result

The task was successfully completed and validated:

- Docker images built successfully
- React frontend containerized and served by Nginx
- Java 17 / Spring Boot backend containerized
- H2 database configured with persistent storage
- Frontend and backend launched using Docker Compose
- Backend health endpoint returned `UP`
- REST API returned the expected product data
- CRUD operations were tested successfully in Postman
- React frontend successfully displayed backend data

✅ **Additional Docker task completed successfully.**
