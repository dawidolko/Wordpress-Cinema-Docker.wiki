# Getting Started

## Prerequisites

- Docker with Compose. Nothing else: no local PHP or MySQL.

## Clone and start

```bash
git clone https://github.com/dawidolko/Wordpress-Cinema-Docker.git
cd Wordpress-Cinema-Docker
docker compose up -d
```

The start scripts are an alternative, but read the [[FAQ]] first: they delete the database volume and prune Docker images before starting.

```bash
./start.sh     # macOS / Linux
start.bat      # Windows
```

## Finish the WordPress installer

1. Open http://localhost:8080 and complete the installer once. The database connection is already set by Compose (database `wpdb` on host `db:3306`).
2. In **Appearance, Themes**, activate **Cinema House**.

## Stop

```bash
docker compose down        # keeps the database volume
docker compose down -v     # also removes the database
```

## Open the database from the host

MySQL is published on port **3307** (`localhost:3307`). The database name and user are set in `docker-compose.yml`.

There are no build, test or lint commands; the project is configuration plus third-party WordPress code.
