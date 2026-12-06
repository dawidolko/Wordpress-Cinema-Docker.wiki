# FAQ

**Running `start.sh` wiped my site.**
Both start scripts run `docker-compose down --volumes` (which deletes the `db_data` volume) and `docker system prune -a -f` (which removes all unused images, containers and networks on your machine, not only this project's) before starting. Use `docker compose up -d` if you want to keep your data and images.

**The script prints "Login: admin | admin", but that login does not work.**
No WordPress user is created automatically. You create the admin account yourself in the installer at http://localhost:8080.

**`docker-compose: command not found`.**
The scripts call the old `docker-compose` binary. With Compose v2, run `docker compose up -d` directly.

**`start.sh` tries to open Docker with `open -a Docker`.**
That command only exists on macOS. On Linux, start the Docker daemon yourself before running the script.

**`start.bat` does not get past the Docker check.**
The `if %errorlevel% neq 0 (` block that starts Docker Desktop is never closed in the script. If it misbehaves, run `docker compose up -d` instead.

**Port 8080 or 3307 is already in use.**
Change the host side of the port mapping in `docker-compose.yml` (`"8080:80"`, `"3307:3306"`).

**Is Cinema House the project's own theme?**
No. Its `style.css` names pewilliams (Ovation Themes) as the author under the GNU GPL. The repository adds an accessibility panel to it in `functions.php`.

**Which WordPress version runs?**
Whatever `wordpress:latest` is when the image is pulled. The bundled themes and plugins were saved at specific versions (for example WooCommerce 9.6.2), so pin the image tag if a newer WordPress causes trouble.

**Can I reuse the code under MIT?**
Only the Docker setup (`docker-compose.yml`, `start.sh`, `start.bat`). The themes and plugins are GPL, and the sample images follow the theme vendors' terms.
