# BookStack (Wiki) via Docker Compose

A production-ready stack for deploying BookStack and its MariaDB backend in Docker containers. Designed with strict separation of secrets and persistent data.

## Architecture

The `docker-compose.yml` includes the following core services:
* **bookstack** — Main BookStack web application container.
* **bookstack_db** — MariaDB database backend isolated within the Docker network.

## Deployment Preparation

1. Clone the repository into a working directory on the server:
   ```bash
   git clone [https://github.com/malikovai/bookstack_by_docker_compose.git](https://github.com/malikovai/bookstack_by_docker_compose.git) .
   ```
2. Create the environment configuration file .env based on the provided template:
   ```bash
   cp .env.example .env
   ```
3. Edit .env to specify secure credentials and the application encryption key (APP_KEY).

## Running the Stack

Deploy and start the containers in the background:
   ```bash
   docker compose up -d
   ```

## Maintenance and Backups

All stack data is persistent and isolated from Docker configuration files via local host volume mounts (./bookstack_app_data and ./bookstack_db_data). To perform a safe backup, stop the stack gracefully and backup the designated data directories:
   ```bash
   docker compose down
   # Perform backup of local data folders
   docker compose up -d
   ```

## Security Posture

Persistent data directories and the local secrets file (.env) are explicitly declared in .gitignore to prevent accidental commits. All sensitive data, including the critical APP_KEY, is injected exclusively via environment variables.
