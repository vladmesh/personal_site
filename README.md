# Personal Site

A personal portfolio site split into a frontend (Astro) and a backend (FastAPI), deployed as a small Docker Compose stack.

## Layout

```
personal_site/
├── infra/              # Infrastructure
│   ├── docker-compose.yml        # Base compose (dev/local build)
│   ├── docker-compose.dev.yml    # Development override
│   ├── docker-compose.prod.yml   # Standalone production stack (ghcr images + Caddy on 80/443)
│   ├── docker-compose.tunnel.yml # Production stack behind a Cloudflare Tunnel (what deploy.yml ships)
│   ├── configs/                  # Configuration (Caddy)
│   └── scripts/                  # Scripts (init-db.sh)
├── services/
│   ├── frontend/       # Astro site
│   └── backend/        # FastAPI + SQLAlchemy + Alembic
├── docs/               # Documentation
└── shared/             # Shared resources (OpenAPI specs)
```

## Quick start

### Development

```bash
# Create the .env file for the dev environment
cat > infra/.env << EOF
POSTGRES_PASSWORD=devpassword
EOF

# Start all services in dev mode
make dev

# Or rebuild first
make dev-build
```

Once it is up:
- Frontend: http://localhost:4321
- Backend API: http://localhost:8000
- API docs: http://localhost:8000/docs
- PostgreSQL: localhost:5432

### Production

```bash
# Set the production environment variables
cat > infra/.env << EOF
POSTGRES_PASSWORD=<secure-password>
POSTGRES_DB=personal_site
POSTGRES_USER=postgres
BACKEND_CORS_ORIGINS=https://your-domain.example
EOF

# Build and start
make build
make start
```

## Main commands

```bash
make help              # List all available commands

# Docker Compose
make dev               # Start the dev environment
make build             # Build all services
make start             # Start production
make stop              # Stop everything
make clean             # Stop and remove volumes
make logs              # Logs of all services

# Backend
make backend-shell     # Open a shell in the backend container
make backend-migrate   # Apply database migrations
make backend-migration NAME="description"  # Create a new migration

# Tests (in Docker)
make test              # All tests with coverage
make test-unit         # Unit tests only (SQLite)
make test-integration  # Integration tests only (PostgreSQL)

# Code quality (in Docker)
make lint              # Run the linter
make format            # Format the code
make typecheck         # Type checking

# Pre-commit hooks
make pre-commit-install  # Install the git hooks

# Frontend
make frontend-shell    # Open a shell in the frontend container
make frontend-build    # Build the frontend locally
make frontend-lint     # Lint the frontend
```

## Development setup

### First-time setup

```bash
# 1. Clone the repository
git clone https://github.com/vladmesh/personal_site.git
cd personal_site

# 2. Install the git hooks (format on commit, checks before push)
make pre-commit-install

# 3. Create the .env file
cat > infra/.env << EOF
POSTGRES_PASSWORD=devpassword
EOF

# 4. Start the dev environment
make dev
```

### Git hooks

After `make pre-commit-install`:

- **pre-commit** formats the code (`ruff format`) and fixes lint issues (`ruff check --fix`) on every commit.
- **pre-push** runs the linter, the type checker and all tests in Docker, and blocks the push if anything fails.

### Tests

All tests run in Docker; no local Python is needed.

```bash
make test              # All tests with coverage
make test-unit         # Unit tests only (fast, in-memory SQLite)
make test-integration  # Integration tests only (real PostgreSQL + HTTP requests)
```

- **Unit tests** use in-memory SQLite: fast and isolated.
- **Integration tests** start a real PostgreSQL and call the API over HTTP.

### Code quality

```bash
make lint              # Linter (ruff)
make format            # Auto-format
make typecheck         # Type checking (mypy)
```

These commands also run in Docker and need no local dependencies.

## Services

### Frontend

An Astro app in Russian and English that loads profile data from the backend API (`/api/v1/profile/full`).

- **Stack**: Astro, Tailwind CSS, TypeScript
- **Port (dev)**: 4321
- **Docs**: [services/frontend/README.md](services/frontend/README.md)

### Backend

A FastAPI REST API with async access to PostgreSQL.

- **Stack**: FastAPI, SQLAlchemy 2.0 (async), Alembic, asyncpg
- **Port (dev)**: 8000
- **Docs**: [services/backend/README.md](services/backend/README.md)

## Development notes

### Requirements

- Docker and Docker Compose
- (Optional) Poetry for local backend development
- (Optional) Node.js 20+ for local frontend development

### Branches

`main` is the production branch: every push to it is deployed. Work goes through pull requests into `main`.

### Adding a migration

```bash
# 1. Update the models in services/backend/src/app/models/
# 2. Create the migration
make backend-migration NAME="add user table"
# 3. Apply it
make backend-migrate
```

### CI

GitHub Actions runs on every push and pull request:

- **Lint**: ruff and mypy.
- **Test** (after lint passes): unit tests (SQLite) and integration tests (PostgreSQL in Docker).

All checks run in Docker containers, the same as locally. See [.github/workflows/ci.yml](.github/workflows/ci.yml).

## Deployment

A push to `main` (or a manual `workflow_dispatch`) runs the `Deploy` workflow: CI → build images to ghcr → deploy to the VPS over SSH. See [.github/workflows/deploy.yml](.github/workflows/deploy.yml).

The workflow puts the [infra/docker-compose.tunnel.yml](infra/docker-compose.tunnel.yml) stack (`postgres + backend + frontend + caddy + cloudflared`) into `~/personal_site` of the deploy user and runs `docker compose pull backend frontend && docker compose up -d`. No ports are exposed: the only way in is a Cloudflare Tunnel to the internal Caddy at `caddy:8080` ([infra/configs/Caddyfile.tunnel](infra/configs/Caddyfile.tunnel)). Migrations run on backend start (`alembic upgrade head` in the entrypoint).

The workflow is built for a shared host: no `sudo`, Docker may be rootless, no `prune`, nothing outside `~/personal_site`, and it **never writes `.env`**, which holds the only copy of the database password, the admin hash and the tunnel token. If `.env` is missing, the deploy fails.

For a dedicated VPS there is [infra/docker-compose.prod.yml](infra/docker-compose.prod.yml), where Caddy itself serves 80/443 and gets a Let's Encrypt certificate; the workflow does not use it.

To run your own instance (a fork):

1. **Cloudflare Tunnel**: create a tunnel with the public hostname `your-domain` (and `www`) → `http://caddy:8080` and take its token.
2. **On the server**: Docker with Compose v2 (rootless is fine) and `~/personal_site/.env` (mode 0600) with `POSTGRES_PASSWORD`, `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH` (PBKDF2, `python -m app.security '<password>'`), `ADMIN_SECRET_KEY`, `SITE_DOMAIN`, `SITE_BRAND`, `TUNNEL_TOKEN`, `REGISTRY_OWNER`. Compose interpolates `.env`, so write each `$` in the hash as `$$`.
3. **GitHub**: an environment `production` (deployment branches: `main`) with the secrets `VPS_HOST`, `VPS_USER`, `VPS_SSH_PORT`, `VPS_SSH_KEY` (a private key; its public half goes into the user's `~/.ssh/authorized_keys`, `restrict` is fine). The repo variable `SITE_DOMAIN` turns on a smoke check of `https://SITE_DOMAIN` after the deploy; `DEPLOY_DIR` overrides `personal_site`. `REGISTRY_OWNER` comes from the repository owner (`github.repository_owner`); the ghcr packages must be public, because the workflow does not log in to the registry on the server.
4. Push to `main`: a few minutes later the site is live at `https://your-domain`. Content is edited in the admin at `https://your-domain/admin`.

## Roadmap

See [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md).
