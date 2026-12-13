# PingWatch

PingWatch is an API and website uptime monitoring application designed to track endpoint availability, response times, and historical health status.

## Technology Stack

- Backend: Java 21, Spring Boot
- Frontend: Angular
- Database: PostgreSQL 17
- Database migrations: Flyway
- Build tool: Maven
- Development environment: Docker and VS Code Dev Containers

## Development Setup

### Prerequisites

- Docker Desktop
- Git
- Visual Studio Code
- VS Code Dev Containers extension

### 1. Set up shared infrastructure

Follow the setup instructions in the [dev-infrastructure repository](https://github.com/govindasb/dev-infrastructure).

### 2. Clone PingWatch

```bash
git clone https://github.com/govindasb/pingwatch.git
cd pingwatch
code .
```

### 3. Open the development container

Open the VS Code Command Palette and select:

`Dev Containers: Reopen in Container`

### 4. Verify the development environment

Run the following commands inside the container:

```bash
java -version
mvn -version
```

The development container provides Java 21, Maven, shared dependency caching, and connectivity to the PostgreSQL infrastructure.

## Project Status

Under active development.

The initial development environment is configured. Application implementation, database migrations, and frontend development are planned for subsequent milestones.