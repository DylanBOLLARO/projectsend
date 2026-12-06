# ProjectSend Setup

Docker Compose deployment of [ProjectSend](https://www.projectsend.org/) (file sharing), backed by MariaDB and exposed to the internet through a Cloudflare Tunnel.

## Architecture

| Service      | Container                | Role                                              |
|--------------|--------------------------|---------------------------------------------------|
| `projectsend`| `projectsend`            | ProjectSend web app (port 80, internal only)      |
| `database`   | `projectsend-database`   | MariaDB 10.11 (port 3306, internal only)          |
| `cloudflare` | `projectsend-cloudflare` | `cloudflared` tunnel publishing the app           |

No port is published on the host: the app is reachable only through the Cloudflare Tunnel.

## Prerequisites

- Docker and Docker Compose v2
- A Cloudflare account with a domain managed by Cloudflare (Zero Trust enabled)

## 1. Create the Cloudflare Tunnel

1. Open the Cloudflare Zero Trust dashboard, then **Networks → Tunnels → Create a tunnel** (type: *Cloudflared*).
2. Copy the tunnel **token**.
3. Add a **public hostname** to the tunnel:
   - Hostname: the domain you want to use (e.g. `files.example.com`)
   - Service type: `HTTP`
   - URL: `projectsend:80`

## 2. Configure environment variables

Copy the template and fill in the values:

```bash
cp .env.template .env
```

| Variable              | Description                                  |
|-----------------------|----------------------------------------------|
| `MYSQL_USER`          | Database user for ProjectSend                |
| `MYSQL_PASSWORD`      | Password of that user                        |
| `MYSQL_DATABASE`      | Database name (default: `projectsend`)       |
| `MYSQL_ROOT_PASSWORD` | MariaDB root password                        |
| `TUNNEL_TOKEN`        | Cloudflare Tunnel token from step 1          |

Use strong, unique passwords. `.env` is git-ignored and must never be committed.

## 3. Start the stack

```bash
docker compose up -d
docker compose ps
```

## 4. Run the ProjectSend installer

Open your public hostname in a browser and fill in the database form:

| Field         | Value                                                  |
|---------------|--------------------------------------------------------|
| Database host | `database` (or `projectsend-database`)                 |
| Database name | value of `MYSQL_DATABASE`                              |
| Username      | value of `MYSQL_USER`                                  |
| Password      | value of `MYSQL_PASSWORD`                              |

> The host must be `database` or `projectsend-database`. Names such as `projectsend_database` (underscore) do not resolve and cause
> `getaddrinfo ... Name does not resolve`.

Then create the administrator account when prompted.

## Data and persistence

| Host path           | Content                          |
|---------------------|----------------------------------|
| `./config`          | ProjectSend configuration        |
| `./projectsend_data`| Uploaded files                   |
| `./mariadb_data`    | Database files                   |

> MariaDB stores its data in `/var/lib/mysql` inside the container. The compose file currently mounts `./mariadb_data` on `/data`,
> so the database is **not persisted** across container recreation. Change the mount to `./mariadb_data:/var/lib/mysql` before
> using this in production.

These folders are git-ignored. Back them up regularly.

## Common commands

```bash
docker compose logs -f              # follow all logs
docker compose logs -f projectsend  # follow one service
docker compose restart              # restart the stack
docker compose pull && docker compose up -d   # update images
docker compose down                 # stop and remove containers (data is kept)
```

## Troubleshooting

- **`Name does not resolve` for the database**: use `database` as the DB host (see step 4).
- **Site unreachable**: check `docker compose logs cloudflare`, the tunnel token, and that the public hostname points to `projectsend:80`.
- **Access denied for the database user**: credentials in `.env` are applied only on the first database initialization. If you change them afterwards, recreate the database data folder or update the user inside MariaDB.
