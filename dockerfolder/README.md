# Pet Adoption Application - Docker Setup

This directory contains Docker configuration files for the Pet Adoption application, including both frontend (React) and backend (Spring Boot) services.

## Files Overview

- `Dockerfile.frontend` - Docker configuration for the React frontend application
- `Dockerfile.backend` - Docker configuration for the Spring Boot backend application
- `docker-compose.yml` - Orchestrates all services (frontend, backend, MySQL database)
- `nginx.conf` - Nginx configuration for the frontend service
- `.dockerignore` - Files to exclude from Docker build context

## Quick Start

1. **Build and run all services:**
   ```bash
   cd dockerfolder
   docker-compose up --build
   ```

2. **Run in detached mode:**
   ```bash
   docker-compose up -d --build
   ```

3. **Stop all services:**
   ```bash
   docker-compose down
   ```

4. **Stop and remove volumes:**
   ```bash
   docker-compose down -v
   ```

## Repository Sources

The Docker setup automatically clones the source code from the following GitHub repositories:
- **Frontend:** [https://github.com/HEMANTH-2005-09-2005/petadp_front.git](https://github.com/HEMANTH-2005-09-2005/petadp_front.git)
- **Backend:** [https://github.com/HEMANTH-2005-09-2005/petadp_back.git](https://github.com/HEMANTH-2005-09-2005/petadp_back.git)

## Services

### Frontend (React + Vite)
- **Port:** 80
- **URL:** http://localhost
- **Technology:** React 18, Vite, Material-UI
- **Build:** Multi-stage build with Nginx for production

### Backend (Spring Boot)
- **Port:** 8089
- **URL:** http://localhost:8089
- **Technology:** Spring Boot 3.2.3, Java 21, JWT Authentication
- **Database:** MySQL 8.0

### Database (MySQL)
- **Port:** 3306
- **Database:** pet_adoption
- **Root Password:** root
- **User:** petuser / petpass

## Environment Variables

The backend service uses the following environment variables:
- `SPRING_DATASOURCE_URL` - Database connection URL
- `SPRING_DATASOURCE_USERNAME` - Database username
- `SPRING_DATASOURCE_PASSWORD` - Database password
- `JWT_SECRET` - JWT signing secret
- `JWT_EXPIRATION` - JWT token expiration time

## Development

### Building individual services:

**Frontend only:**
```bash
cd dockerfolder
docker build -f Dockerfile.frontend -t pet-adoption-frontend .
```

**Backend only:**
```bash
cd dockerfolder
docker build -f Dockerfile.backend -t pet-adoption-backend .
```

### Viewing logs:
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f mysql
```

## Health Checks

All services include health checks:
- **Frontend:** HTTP check on port 80
- **Backend:** HTTP check on `/actuator/health` endpoint
- **MySQL:** MySQL ping check

## Network

All services communicate through the `pet-adoption-network` bridge network. The frontend nginx configuration proxies API requests to the backend service.

## Data Persistence

MySQL data is persisted in a Docker volume named `mysql_data`. To reset the database, remove the volume:

```bash
docker-compose down -v
docker volume rm dockerfolder_mysql_data
```
