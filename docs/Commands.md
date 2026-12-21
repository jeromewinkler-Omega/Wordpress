# Usage & Command Reference

This guide covers daily operations using Windows PowerShell (via Docker Context) as well as Nginx and firewall administration directly on the Linux VPS.

## PowerShell Commands (Local Management via Docker Context)
- https://docs.docker.com/reference/cli/docker/context/
- https://docs.docker.com/reference/cli/docker/compose/
- https://docs.docker.com/go/formatting/

| Command | Description |
| :--- | :--- |
| `docker context create V-Server --docker "host=ssh://user@IP"` | Creates a remote Docker endpoint over SSH so no files need to be copied to the server. |
| `docker context use V-Server` | Switches the active Docker CLI target from local Docker Desktop to the remote VPS. |
| `docker context use default` | Switches the CLI back to your local machine. |
| `docker network create internal_network` | Creates the external bridge network required by `docker-compose.yml`. |
| `docker -c V-Server network ls`| Shows active network in Docker Context|
| `docker compose up -d`| Reads local `docker-compose.yml` + `.env` and starts `db` and `wordpress` in detached mode on the VPS. |
| `docker -c V-Server compose up -d --build --remove-orphans` | Builds container new after changes and removes old one|
| `docker compose down` | Stops and removes the containers while preserving named volumes (`mariadb_daten`, `wordpress_daten`). |
| `docker compose -f "C:\path\to\your\wordpress\docker-compose.yml" down`| Stops and delets container as well as your corresponding network but your data will be safed|
| `docker compose -p wordpress stop`| Stops container from another directory|
| `docker compose down -v` | Stops containers **and deletes all persistent volumes** (use only for a clean reset). |
| `docker ps` | Lists active containers, their status, and port mappings on the VPS. |
| `docker -c V-Server logs -f wordpress` | Streams real-time startup and Apache/PHP logs from the WordPress container. |
| `docker -c V-Server image list --format "table {{.ID}}\t{{.Repository}}\t{{.Tag}}\t{{.Size}}"`| Table specifies which fields you want to see its output.|
| `docker -c V-Server inspect -f "Status: {{.State.Status}} \| Restarts: {{.RestartCount}}" wordpress db`| Status: running / Restarts: 0|
| `docker -c V-Server exec wordpress pkill -15 httpd` |Test-kill - wordpress|
| `docker -c V-Server exec db kill -15 1`|Test-kill - db|


## Nginx & Firewall Commands (On the Linux VPS)

| Command | Category | Description |
| :--- | :--- | :--- |
| `sudo nginx -t` | Nginx Validation | Tests the Nginx configuration syntax before applying changes. |
| `sudo systemctl reload nginx` | Nginx Apply | Reloads Nginx gracefully without dropping active connections. |
| `sudo systemctl restart nginx` | Nginx Service | Fully restarts the Nginx daemon. |
| `ps aux \| grep -E "nano\|vi"`| Process Management| Find open Editor|
| `kill -9 <PID>`| Process Management| Kill Prozess PID |
| `sudo ufw allow 8080/tcp` | Firewall | Opens port `8080` directly (only needed for initial testing without Nginx). |
| `sudo ufw deny 8080/tcp` | Firewall Hardening | Closes direct external access to `:8080` once Nginx reverse proxy is active. |
| `sudo ufw status` | Firewall Status | displays active firewall rules and permissions. |   
