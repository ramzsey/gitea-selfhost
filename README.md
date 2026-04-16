## Gitea Self-Hosted

Simple `docker-compose` setup for a self-hosted Gitea instance with Postgres.

### Prerequisites

- **Git**: to clone this repository
- **Docker** and **Docker Compose**: installed and running on your machine

### 1. Clone the repository

```bash
git clone https://github.com/ramzsey/gitea-selfhost.git
cd gitea-selfhost
```

### 2. Configure `.env`

```bash
cp .env.example .env
```

### 3. Start

From the project root, run:

```bash
docker compose up -d
```

### 4. Reverse proxy (nginx or Caddy)

For production put Gitea behind a reverse proxy such as **nginx** or **Caddy**.  