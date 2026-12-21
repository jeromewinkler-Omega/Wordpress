---
sidebar_position: 1
---

# Bitnami WordPress & MariaDB via Docker Context

This project deploys a production-ready **Bitnami WordPress** instance paired with a **MariaDB** database onto a remote Virtual Private Server (VPS) using Docker Compose and **Docker Context**. Instead of manually copying configuration files to the remote server, all containers, volumes, and networks are orchestrated directly from a local Windows PowerShell environment over SSH and exposed securely via an Nginx reverse proxy.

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
- **PowerShell** (Windows) or a compatible terminal.

## Features
- **Remote Deployment (`docker context`):** Executes `docker compose` locally against the remote Docker daemon over SSH — it is not necessary to copy or clone the images onto the VPS.
- **Isolated Container Networking (`internal_network`):** Separates database traffic from external networks so `db` is only reachable by `wordpress`.
- **Environment-Driven Secrets (`.env`):** Keeps credentials and server IPs outside of version control while injecting them cleanly into `docker-compose.yml`.
- **Nginx Proxy Integration:** Routes external HTTP/HTTPS traffic cleanly to the rootless Bitnami WordPress container on port `8080`.

## Quickstart
Follow these steps to launch the stack from your local machine:

1. **Clone the repository** locally and navigate into the project directory.

Powershell:
```powershell
git clone <YOUR_REPOSITORY_URL>
cd MC_Mod_DevSecOps
Copy-Item example.env .env
```
for Mac/Linux systems use: 
```bash
git clone <YOUR_REPOSITORY_URL>
cd MC_Mod_DevSecOps
cp example.env .env
```
4. **change the information in the `.env` to your needs** 
5. **Create and switch to your remote Docker Context** pointing to your VPS via SSH 
```
docker context create V-Server --docker host=ssh://root@203.0.113.10"
docker context use V-Server
```
6. **Create the external Docker network** on the remote host:
```
docker network create internal_network
```
7. **Add server block** to your `/etc/nginx/sites-enabled/alternatives` like below  :
```
   server {
       listen 80;
       server_name <Server-IP>; # Your Server-IP

       location / {
           proxy_pass http://127.0.0.1:8080;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
```
for full configuration details see [nginx.org](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)

8. **Configure Nginx & Firewall** on the VPS to forward traffic to `127.0.0.1:8080` and verify access via browser.

```bash
sudo ufw allow 8080/tcp
sudo ufw status
```

9. **Deploy the stack**: 
```
docker compose up -d
```

## Usage
This guide covers everyday workflows once the stack is running: accessing WordPress, updating container images safely, backing up persistent volumes, and verifying container resilience.

## 1. Accessing WordPress
- **Public Frontend:** `http://<V_SERVER_IP:8080>` 
- **Admin Dashboard (`wp-admin`):** `http://<V_SERVER_IP>/wp-admin`
- **Credentials:** Use `WP_ADMIN_USER` and `WP_ADMIN_PASSWORD` defined in your local `.env` file.


## 2. Server Blog configuration

1. [Example Configuration](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header)

```
location / {
    proxy_pass       http://localhost:8000;
    proxy_set_header Host      $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

2`proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for`

* **The Problem:** <br/>When a visitor accesses your server through multiple intermediaries (e.g., first through a CDN like Cloudflare and then through your Nginx proxy), X-Real-IP often overwrites previous routing information.
* **The Solution:** <br/>This header acts like a relay baton. According to the NGINX ngx_http_proxy_module Documentation, the $proxy_add_x_forwarded_for variable takes the existing X-Forwarded-For header and appends the current client IP ($remote_addr) separated by a comma (e.g., 203.0.113.5, 198.51.100.2).
* **Benefit for WordPress:** <br/>Security plugins (such as Wordfence) or spam filters can trace the true origin of a visitor or attacker instead of accidentally blocking your own reverse proxy server.



3`proxy_set_header X-Forwarded-Proto $scheme;`

* **The Problem:** <br/>In many reverse proxy setups, Nginx handles SSL/TLS encryption (HTTPS on port 443) and forwards the request internally via unencrypted HTTP to WordPress (on port 8080). As a result, WordPress assumes the visitor is connected over insecure HTTP.
* **The Solution:** <br/>As outlined in the MDN Web Docs on X-Forwarded-Proto and the NGINX Core Module Reference, the $scheme variable captures the original request protocol (http or https) and passes it along to the backend.
* **Benefit for WordPress:** <br/> Prevents Redirect Loops. Without this header, WordPress will continuously redirect the visitor to HTTPS even though they are already using it (ERR_TOO_MANY_REDIRECTS).
	• Avoids Mixed Content. WordPress knows it must serve all images, scripts, and CSS files using https:// so browsers do not display security warnings.


## 3. Testing Self-Healing (`restart: unless-stopped`)
To verify that Docker automatically recovers from unexpected process crashes:

1. **Check the current restart counter:**
```
docker inspect -f "Status: {{.State.Status}} | Restarts: {{.RestartCount}}" wordpress
```
2. **Simulate a process termination inside the container:**
```
docker -c V-Server exec wordpress pkill -15 httpd
```
3. **Trigger a graceful crash inside `db`:**
```
docker -c V-Server exec db kill -15 1
```

4. **Verify recovery after ~5 seconds:**
```
docker -c V-Server inspect -f "Status: {{.State.Status}} | Restarts: {{.RestartCount}}" wordpress db
```
   *(Expected result: `Status: running` and `Restarts` incremented by `1`.)*

For full operational tables see **[Commands](./docs/Commands.md)**.



## References & Sources

The architecture, security practices, and commands in this project are derived from the following official documentation:

- **Bitnami WordPress Container Documentation (Docker Hub / GitHub):**
  - [Bitnami Containers – WordPress README](https://hub.docker.com/r/bitnami/wordpress) – Defines non-root port `8080`, `WORDPRESS_*` environment variables, and `/bitnami/wordpress` persistence paths.
- **MariaDB Official Image Documentation:**
  - [Docker Hub – Official MariaDB Image](https://github.com/bitnami/containers/tree/main/bitnami/mariadb#persisting-your-database) – Specifies `MARIADB_ROOT_PASSWORD`, `MARIADB_DATABASE`, and `/var/lib/mysql` volume structure.
- **Docker Context & Compose Documentation:**
  - [Docker Docs – Docker Context](https://docs.docker.com/reference/cli/docker/context/) – Explains remote SSH orchestration without copying files to the target host.
  - [Docker Quickstart – Compose File Reference](https://docs.docker.com/compose/gettingstarted/) – Covers `.env` variable interpolation, `depends_on`, and `external` networks.
- **Nginx Reverse Proxy & Firewall:**
  - [Nginx Docs – HTTP Proxy Module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_purge) – Details `proxy_pass`, `proxy_set_header`, and `client_max_body_size`.




