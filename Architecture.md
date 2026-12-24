# Architecture

Two containers and one shared folder. WordPress core comes from the official image; the repository holds only what makes this site different.

## Folder structure

```text
docker-compose.yml     the two services and the database volume
start.sh, start.bat    start scripts (they reset the project first, see the FAQ)
wp-content/
  themes/              Cinema House (the active theme of the site), Astra, Neve and the default themes
  plugins/             WooCommerce, Elementor, Presto Player, WPForms Lite and others
  uploads/             pictures of the site
  languages/           Polish translation files
docs/readme/           pictures of the README
```

## The two services

```mermaid
flowchart LR
  B[Browser] -->|localhost:8080| W[wordpress<br/>wordpress:latest]
  W -->|db:3306| D[db<br/>mysql:8.0]
  F[./wp-content] --- W
  V[(volume db_data)] --- D
  G[Database client] -->|localhost:3307| D
```

## Where the data lives

| What | Where | In the repository |
| --- | --- | --- |
| Themes, plugins, uploads, translations | `wp-content/`, mounted into the container | Yes |
| Pages, films, products, accounts, settings | MySQL, in the volume `db_data` | No |
| WordPress core | The `wordpress` image | No |

A fresh clone therefore starts with an empty database, and the installer of WordPress runs once. See [[Getting Started|Getting-Started]].

## Key decisions

- **Only `wp-content` is mounted.** WordPress core stays in the image, so updating it means pulling a newer image.
- **MySQL on host port 3307.** A MySQL server already running on the computer keeps its usual port.
- **Local use only.** The database account in [`docker-compose.yml`](https://github.com/dawidolko/Wordpress-Cinema-Docker/blob/main/docker-compose.yml) is a plain local default. Change it before putting the project anywhere public.
