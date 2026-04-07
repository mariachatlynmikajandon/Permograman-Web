# Full-Stack Dockerized Web Setup

This repository contains a full-stack web application setup using a modern stack:
- **Frontend**: React with Vite (TypeScript)
- **Backend**: Golang (with Air for hot-reloading)
- **Database**: PostgreSQL 15

Everything is orchestrated using Docker and Docker Compose to provide consistent environments across development, staging, and production.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Environments

The project is split into multiple docker-compose configuration files to handle different environments cleanly. The main `docker-compose.yml` file contains the base configuration, which is extended by environment-specific files.

### 🛠️ Development Environment

The development environment features hot-reloading for both the frontend (via Vite) and the backend (via Air). Volumes are mounted so your local changes are reflected immediately in the containers.

**Services & Ports:**
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8080
- **Database**: localhost:5432

**Run Development Mode:**
To start the development server, run:
```bash
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

### 🧪 Staging Environment

The staging environment simulates a production-like setup. It builds the production assets for the frontend and compiles the Go binary for the backend, but may omit some strict production optimizations depending on your configuration.

**Run Staging Mode:**
```bash
docker-compose -f docker-compose.yml -f docker-compose.staging.yml up -d --build
```

### 🚀 Production Environment

The production environment is optimized for performance and security. It utilizes multi-stage Docker builds to keep image sizes small.

**Run Production Mode:**
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
```

## Stopping the Containers

To stop the running containers for any environment, use `Ctrl+C` if running interactively, or run:
```bash
docker-compose down
```

*Note: Add `-v` to the down command (`docker-compose down -v`) if you want to also remove the database volumes (this will erase your database data).*

## Project Structure

```
├── backend/                  # Golang backend application
│   ├── Dockerfile.dev        # Development Dockerfile (uses Air)
│   ├── Dockerfile.prod       # Production Dockerfile (multi-stage build)
│   └── main.go               # Entry point for backend
├── frontend/                 # React (Vite) frontend application
│   ├── Dockerfile.dev        # Development Dockerfile
│   ├── Dockerfile.prod       # Production Dockerfile (uses Nginx)
│   ├── src/                  # Source files
│   └── package.json          # Dependencies
├── docker-compose.yml        # Base compose file (services, networks, volumes)
├── docker-compose.dev.yml    # Dev overrides (ports, volumes, hot-reload)
├── docker-compose.staging.yml # Staging overrides
└── docker-compose.prod.yml   # Production overrides
```
