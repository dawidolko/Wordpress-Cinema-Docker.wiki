# Deployment

The project runs locally only. There is no hosted instance, no CI workflow and no production configuration.

## How it runs

```mermaid
flowchart LR
  B[Browser :8080] --> W[wordpress:latest]
  W -->|db:3306| M[(mysql:8.0)]
  W --- C[./wp-content mounted at /var/www/html/wp-content]
  M --- V[(volume db_data)]
  H[DB client :3307] --> M
```

- `wordpress` mounts `./wp-content`, so theme, plugin and upload changes made in the WordPress admin land in the repository folder.
- `db` stores its data in the named volume `db_data`, which survives `docker compose down` but not `down -v` or the start scripts.
- Both services use `restart: always`.

## Environment variables

Set in [`docker-compose.yml`](https://github.com/dawidolko/Wordpress-Cinema-Docker/blob/main/docker-compose.yml):

| Name | Service | Purpose |
| --- | --- | --- |
| `WORDPRESS_DB_HOST` | wordpress | Database host and port (`db:3306`) |
| `WORDPRESS_DB_NAME` | wordpress | Database name |
| `WORDPRESS_DB_USER` | wordpress | Database user |
| `WORDPRESS_DB_PASSWORD` | wordpress | Database user password |
| `MYSQL_DATABASE` | db | Database created on first start |
| `MYSQL_USER` | db | User created on first start |
| `MYSQL_PASSWORD` | db | That user's password |
| `MYSQL_ROOT_PASSWORD` | db | MySQL root password |

The values in the compose file are development defaults. Change them before exposing the stack anywhere beyond your own machine.
