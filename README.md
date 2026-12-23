---
sidebar_position: 1
---

# Bitnami WordPress & MariaDB via Docker Context

This project deploys a production-ready **Official WordPress (`7.2-apache`)** instance paired with a **MariaDB (`11.8`)** database onto a remote Virtual Private Server (VPS) using Docker Compose and **Docker Context**. Instead of manually copying configuration files to the remote server, all containers and volumes are orchestrated directly from a local Windows PowerShell environment over SSH and optionally exposed via an Nginx reverse proxy.


## Table of Contents
- [Prerequisites](#prerequisites)
- [Features](#features)
- [Quickstart](#quickstart)
- [Usage](#usage)
- [Reference](#references--sources)
- [Commands](./docs/Commands.md)
- [Checklist](./docs/Checklist.md)


## Prerequisites
To clone and deploy this repository, you need:
- **Git** installed locally to clone the repository.
- **Docker Desktop / Docker CLI** installed locally (supports `docker context` and `docker compose`).
- **SSH access** (key-based authentication recommended) to a Linux VPS with **Docker Engine** and **Nginx** installed.
- **PowerShell** or **Git Bash**  (Windows) or a compatible terminal.

## Features
- **Remote Deployment (`docker context`):** Executes `docker compose` locally against the remote Docker daemon over SSH — it is not necessary to copy or clone the images onto the VPS.
- **Environment-Driven Secrets (`.env`):** Keeps credentials and server IPs outside of version control while injecting them cleanly into `docker-compose.yml`.


## Quickstart
Follow these steps to launch the stack from your local machine:

1. **Clone the repository** locally and navigate into the project directory.

Powershell:
```powershell
git clone git@github.com:jeromewinkler-Omega/Wordpress.git
cd Wordpress
Copy-Item example.env .env
```
for Mac/Linux systems use: 
```bash
git clone git@github.com:jeromewinkler-Omega/Wordpress.git
cd Wordpress
cp example.env .env
```
> [!NOTE] 
> 2. **change the information in the `.env` to your needs** 
3. **Create and switch to your remote Docker Context** pointing to your VPS via SSH 
```
docker context create V-Server --docker host=ssh://root@203.0.113.10"
docker context use V-Server
```

4. **Configure Nginx & Firewall** 

```bash
sudo ufw allow 8080/tcp
sudo ufw status
```

5. **Deploy the stack**: 
```
docker compose up -d
```

## Usage
This guide covers everyday workflows once the stack is running: accessing WordPress, updating container images safely, backing up persistent volumes, and verifying container resilience.

## 1. Accessing WordPress
- **Public Frontend:** `http://<V_SERVER_IP:8080>` 
- **Admin Dashboard (`wp-admin`):** `http://<V_SERVER_IP>/wp-admin`
- **Credentials:** Use `WP_ADMIN_USER` and `WP_ADMIN_PASSWORD` defined in your local `.env` file.



## 2. Testing Self-Healing (`restart: unless-stopped`)
To verify that Docker automatically recovers from unexpected process crashes:

1. **Check the current restart counter:**
```bash
docker -c V-Server inspect -f "Status: {{.State.Status}} | Restarts: {{.RestartCount}}" wordpress db 
```
2. **Simulate a process termination inside `wordpress` (Apache):**
```bash
docker compose exec wordpress pkill -15 apache2
```
3. **Trigger a graceful crash inside `db` (MariaDB):**
```bash
docker compose exec db kill -15 1
```
4. **Verify recovery after ~5 seconds:**
```bash
docker compose inspect -f "Status: {{.State.Status}} | Restarts: {{.RestartCount}}" wordpress db
```
> [!NOTE]
> *(Expected result: `Status: running` and `Restarts` incremented by `1`.)*


For full operational tables see **[Commands](./docs/Commands.md)**.



## References & Sources

The architecture, security practices, and commands in this project are derived from the following official documentation:

- **WordPress Container Documentation (Docker Hub / GitHub):**
  - [Wordpress](https://hub.docker.com/_/wordpress) – Defines non-root port `8080`, `WORDPRESS_*` environment variables, and `/var/www/html` persistence paths.
- **MariaDB Official Image Documentation:**
  - [Docker Hub – Official MariaDB Image](https://github.com/bitnami/containers/tree/main/bitnami/mariadb#persisting-your-database) – Specifies `MARIADB_ROOT_PASSWORD`, `MARIADB_DATABASE`, and `/var/lib/mysql` volume structure.
  - **MariaDB Healtcheck** [Healthcheck.sh](https://mariadb.com/docs/server/server-management/automated-mariadb-deployment-and-administration/docker-and-mariadb/using-healthcheck-sh)
- **Docker Context & Compose Documentation:**
  - [Docker Docs – Docker Context](https://docs.docker.com/reference/cli/docker/context/) – Explains remote SSH orchestration without copying files to the target host.
  - [Docker Quickstart – Compose File Reference](https://docs.docker.com/compose/gettingstarted/) – Covers `.env` variable interpolation, `depends_on`, and `external` networks.





