# SuzzyRoyal — Interactive Wireframe

Static HTML/CSS/JavaScript website with Nginx, Docker and Docker Compose. Includes the customer and admin prototype, Report Product Issue and browser-local demo data.

## Deployment

This project requires Docker Engine and Docker Compose. It is buildless, so npm and a database are not required. The Nginx Alpine base image is not architecture-pinned, allowing Docker to select the native image for the Oracle VM.

Extract the archive and upload its contents (including hidden files) into your GitHub repository. On the Oracle VM, clone your repository and enter the project directory:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL> suzzyroyal-wireframe
cd suzzyroyal-wireframe
sudo docker compose up -d --build
sudo docker compose ps
curl -I http://127.0.0.1:9945/
```

Host port: **9945**. Internal container port: **80**.

Open `http://SERVER_IP:9945/` if the server firewall and network policy permit access. For a Cloudflare tunnel running directly on the host, use `http://127.0.0.1:9945` as the origin. If cloudflared runs in Docker, configure a shared Docker network before using `http://suzzyroyal-wireframe:80` as the origin.

## Deploy updates after pushing to GitHub

```bash
cd /path/to/suzzyroyal-wireframe
git pull
sudo docker compose up -d --build
sudo docker compose ps
```

## Logs

```bash
sudo docker compose logs -f suzzyroyal-wireframe
```

## Demo accounts

- Customer: `customer@suzzyroyal.test` / `Customer123!`
- Admin: `admin@suzzyroyal.test` / `Admin123!`

## Scope and security

This is a low-fidelity interactive prototype, not a production store. Authentication, orders, product issues, and admin responses are simulated in browser localStorage, not synchronized between devices. Demo credentials are visible in the source. Do not enter real customer information, real account passwords or payment details. No real payments, messages or uploads are sent.

Source: SuzzyRoyal wireframe Site, version 2 (commit a46d104), including Report Product Issue. Its HTML, CSS and JavaScript are preserved without modification.
