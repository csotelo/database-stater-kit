# Foundational Data Stack

## Description
This project provides a containerized, robust, and isolated foundational data tier orchestrated via Docker Compose. It is designed to spin up essential database services and their respective management interfaces instantly, ensuring a clean and reproducible environment for software and data engineering workflows.

## Author
**Carlos Eduardo Sotelo Pinto**
Software & Data Engineer | AWS Python Engineer | Open Source Activist
LinkedIn: carlossotelopinto
GitHub: csotelo

## Purpose
The primary purpose of this architecture is to serve as the persistence and message broker layer for hybrid architectures (e.g., Django as the Source of Truth and FastAPI for peripherals) and data engineering pipelines (e.g., Tryton ERP and Metabase ETLs). It eliminates local installation overhead and standardizes the development and analytical environments.

## Components
This stack includes the following containerized services:
* **PostgreSQL:** Primary relational database (Source of Truth / Analytical Layer).
* **pgAdmin4:** Web-based GUI for PostgreSQL management.
* **MongoDB:** NoSQL database for handling bulk data uploads and unstructured data.
* **Mongo Express:** Web-based GUI for MongoDB management.
* **Redis:** In-memory data structure store, used as a broker for Celery queues.
* **Redis Commander:** Web-based GUI for Redis management.
* **Dozzle:** Real-time, lightweight web-based Docker log viewer.

## How to Deploy
1. Ensure you have Docker and Docker Compose installed on your host machine.
2. Clone this repository or copy the "docker-compose.yml" and ".env" template files into your project directory.
3. Verify that the required ports (5432, 5050, 27017, 8081, 6379, 8082, 8888) are available and not currently in use by other local services.

## How to Start
1. Create a ".env" file in the root directory based on the provided template:
    "cp .env.example .env"
2. Populate the ".env" file with your secure credentials.
3. Start the stack in detached mode by running:
    "docker compose up -d"
4. Verify all containers are running and healthy:
    "docker compose ps"

## How to Access
Once the stack is up and running, you can access the services via your browser or database clients using the following default mappings:

| Service | Protocol | Host / Port | Default Credentials (from .env) |
|---|---|---|---|
| PostgreSQL | TCP | localhost:5432 | User: postgres / Pass: [Your_DB_Password] |
| pgAdmin4 | HTTP | http://localhost:5050 | Email: admin@admin.com / Pass: [Your_UI_Password] |
| MongoDB | TCP | localhost:27017 | User: admin / Pass: [Your_Mongo_Password] |
| Mongo Express | HTTP | http://localhost:8081 | User: admin / Pass: [Your_Mongo_Password] |
| Redis | TCP | localhost:6379 | No password by default |
| Redis Commander | HTTP | http://localhost:8082 | No authentication required locally |
| Dozzle (Logs) | HTTP | http://localhost:8888 | No authentication required locally |

## License
This project is licensed under the Apache License, Version 2.0.