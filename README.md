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


## Local Development Setup

PingWatch uses a containerized development environment to ensure consistent tooling across developer machines without requiring local Java or Maven installations.

### 1. Prerequisites

Required:
- Docker Desktop
- Git
- Visual Studio Code
- VS Code Dev Containers extension

Optional:
- DBeaver for database management

Java 21 and Maven are provided by the Dev Container.

### 2. Set Up Shared Infrastructure

Clone the shared development infrastructure repository:

```bash
git clone https://github.com/govindasb/dev-infrastructure.git
cd dev-infrastructure
cp .env.example .env
```

Configure the PostgreSQL credentials in `.env` and initialize the infrastructure:

```bash
./setup.sh
```

This initializes the shared Docker network, persistent volumes and PostgreSQL container.

### 3. Initialize the Database

Connect to PostgreSQL:

```bash
docker exec -it dev-postgres psql -U developer -d postgres
```

Replace `developer` if a different PostgreSQL username was configured.

Create the PingWatch database:

```sql
CREATE DATABASE pingwatch_db;
```

This step is required only during initial database setup.

Exit the PostgreSQL terminal:

```text
\q
```

Flyway manages application schema migrations during application startup.

### 4. Configure PingWatch

Clone the application repository:

```bash
git clone https://github.com/govindasb/pingwatch.git
cd pingwatch
code .
```

Alternatively, open the repository folder directly in VS Code.

Open the VS Code Command Palette and select **Dev Containers: Reopen in Container**.

From the integrated terminal inside the Dev Container:

```bash
cp .env.example .env
```

Update `.env` with the configured database credentials.

Load the environment variables:

```bash
set -a
source .env
set +a
```

Repeat this step whenever opening a new terminal that requires the database configuration.

**Security:** Never commit `.env` or actual credentials to version control.

### 5. Build and Test

```bash
mvn clean verify
```

This compiles the application, executes automated tests and generates an executable Spring Boot JAR.

The PostgreSQL infrastructure must be running for the current application context test.

### 6. Run the Application

```bash
mvn spring-boot:run
```

The application starts on port `8080` by default.

### 7. Verify Application Health

From another terminal inside the Dev Container:

```bash
curl -i http://localhost:8080/actuator/health
```

Expected response: HTTP `200 OK` with a JSON health status of `UP`.

### 8. Daily Development Workflow

Ensure the shared development infrastructure is running before starting PingWatch.

If it is not running, execute the following from the `dev-infrastructure` repository:

```bash
./start.sh
```

When finished developing:

- Stop the Spring Boot application using `Ctrl+C`.
- Stop the Dev Container if it is no longer needed.
- Keep the shared PostgreSQL infrastructure running.

Only execute `./stop.sh` when no other applications require the shared infrastructure.

Stopping PostgreSQL affects all dependent applications. Database records are preserved through the persistent `postgres-data` Docker volume.


### 9. Database Schema Management

- Flyway manages database schema migrations.
- Hibernate validates the database schema.
- Open Session in View is disabled to maintain explicit persistence boundaries.
