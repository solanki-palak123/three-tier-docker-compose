
# Three-Tier Application Using Docker Compose

## Project Overview
This project demonstrates a three-tier application architecture using Docker and Docker Compose.

It consists of three services:

1. **Frontend:** Nginx serves a static HTML webpage.
2. **Backend:** Python Flask provides a REST API.
3. **Database:** PostgreSQL stores application data and accepts connections from the backend.

## Architecture

```text
          User
            |
            v
      Frontend (Nginx)
         Port 8080

      Backend (Flask)
         Port 5000
            |
            v
     Database (PostgreSQL)
         Port 5432
```

All three services run in separate Docker containers and communicate through a Docker Compose network.

## Technologies Used

- Docker
- Docker Compose
- Python
- Flask
- PostgreSQL
- Nginx
- Linux (Ubuntu)

## Project Structure

```text
three-tier-app/
│
├── frontend/
│   ├── Dockerfile
│   └── index.html
│
├── backend/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
│
├── database/
├── compose.yaml
├── .gitignore
└── README.md
```

## How to Run

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd three-tier-app
```

### 2. Build and start containers

```bash
docker compose up -d --build
```

### 3. Check running containers

```bash
docker compose ps
```

### 4. Access the application

Frontend:
http://localhost:8080

Backend API:
http://localhost:5000

Database connection test:
http://localhost:5000/db

### 5. Stop the application

```bash
docker compose down
```

## Key DevOps Concepts Practiced

- Containerization using Docker
- Writing Dockerfiles
- Multi-container orchestration
- Docker Compose services
- Docker networking and DNS
- Environment variables
- Persistent Docker volumes
- Backend and PostgreSQL connectivity
- Container troubleshooting and logs

## Learning Outcome

Built and deployed a multi-container application using Docker Compose, configured service communication, and verified backend connectivity with PostgreSQL.

## Note

This is a learning project. Database credentials are configured with sample values for local practice and should be secured properly in production.
