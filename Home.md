# WordPress Cinema (Docker)

![WordPress Cinema (Docker): a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Wordpress-Cinema-Docker/images/banner.jpg)

A cinema website built on WordPress and run with Docker Compose, made as a project for learning Docker and WordPress. `docker compose up` starts WordPress on port 8080 and MySQL 8 next to it. Only `wp-content` (themes, plugins, uploads, languages) is kept in the repository and mounted into the container; WordPress core comes from the official image.

The site uses the **Cinema House** theme by pewilliams ([Ovation Themes](https://www.ovationthemes.com/)), which the repository adds an accessibility panel to, with WooCommerce and related plugins for selling tickets and Presto Player for trailers. The README describes a film slider, the repertoire with showtimes, trailers, family and school screenings, accounts and a booking form.

There is no hosted demo; the site runs locally.

## Features

- One command to start: `start.sh` / `start.bat` or `docker compose up -d`
- `wp-content` under version control, WordPress core in the image
- MySQL data in the named volume `db_data`
- MySQL published on host port 3307 for GUI clients
- Polish language files in `wp-content/languages`

## Stack

From [`docker-compose.yml`](https://github.com/dawidolko/Wordpress-Cinema-Docker/blob/main/docker-compose.yml) and the plugin and theme headers:

| Part | What |
| --- | --- |
| `wordpress` service | `wordpress:latest`, port 8080 to 80 |
| `db` service | `mysql:8.0`, port 3307 to 3306 |
| Themes | Cinema House 1.3, Astra, Neve, Twenty Twenty-Three, Twenty Twenty-Four, Twenty Twenty-Five |
| Plugins | WooCommerce 9.6.2, Stripe for WooCommerce (`checkout-plugins-stripe-woo`), CartFlows, Cart Abandonment Recovery, Variation Swatches, Elementor 3.27.6, Presto Player, Starter Templates (`astra-sites`), WPForms Lite, Akismet |

## Licences

This repository has parts under different licences (see [LICENSE](https://github.com/dawidolko/Wordpress-Cinema-Docker/blob/main/LICENSE) and [CREDITS.md](https://github.com/dawidolko/Wordpress-Cinema-Docker/blob/main/CREDITS.md)):

- **MIT** (Dawid Olko): the Docker setup only, i.e. `docker-compose.yml`, `start.sh` and `start.bat`.
- **GPL**: the WordPress themes and plugins under `wp-content/` are third-party software under GPL-2.0-or-later, and some themes declare a later GPL version (Cinema House links GPL 3.0). They keep their own copyright notices; see [LICENSE-GPL-2.0.txt](https://github.com/dawidolko/Wordpress-Cinema-Docker/blob/main/LICENSE-GPL-2.0.txt).
- **Vendors' terms**: sample images in `wp-content/uploads/` come from the theme vendors' starter sites.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
