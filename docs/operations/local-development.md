# Local Development

**Status:** Partially Implemented  
**Audience:** All contributors  
**Last Reviewed:** 2026-12-06

> This guide describes the currently available frontend and backend development setup. Some features and integrations are still under development. The frontend currently supports local mock mode.

---

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Node.js | 20 LTS or later | Frontend development |
| pnpm | 8 or later | Package management |
| Rust | 1.75 or later (stable) | Backend development |
| Docker Desktop | Latest | PostgreSQL and Redis |
| Git | 2.40 or later | Version control |

**Optional:**
- `sqlx-cli` — for manually running database migrations.
- VS Code with Rust Analyzer and Tailwind CSS IntelliSense.

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/KanishJebaMathewM/Codrawithm.git
cd Codrawithm
```

### 2. Install dependencies

Run from the repository root:

```bash
pnpm install
```

### 3. Configure the frontend

Copy the example environment file:

```bash
cp apps/web/.env.example apps/web/.env.local
```

The frontend currently runs in local mock mode. The `VITE_API_URL` and `VITE_WS_URL` variables are reserved for future backend integration and do not indicate an active backend connection.

### 4. Configure the backend

Create a file named `apps/api/.env` and add:

```env
PORT=3002
HOST=0.0.0.0
DATABASE_URL=postgres://codrawithm:devpassword@localhost:5432/codrawithm_dev
REDIS_URL=redis://localhost:6379
JWT_SECRET=local-dev-jwt-secret-key-32-chars-long
JWT_EXPIRES_IN=900
CORS_ORIGIN=http://localhost:3000
```

These values are for local development only. Never commit environment files or production secrets.

### 5. Start infrastructure

From the repository root:

```bash
docker compose up -d
```

Check the service status:

```bash
docker compose ps
```

The Docker Compose configuration starts PostgreSQL and Redis with persistent data volumes and health checks.

### 6. Start the backend

Open a terminal:

```bash
cd apps/api
cargo run
```

The backend API runs at:

`http://127.0.0.1:3002`

Database migrations run automatically during backend startup. To run them manually, install SQLx CLI and execute:

```bash
sqlx migrate run
```

### 7. Start the frontend

Open another terminal at the repository root:

```bash
pnpm --filter @codrawithm/web dev
```

Open the frontend at:

`http://localhost:3000`

---

## Repository Structure

```text
Codrawithm/
├── apps/
│   ├── web/                 # React + TypeScript frontend
│   └── api/                 # Rust + Axum backend
├── packages/                # Shared packages
├── docs/                    # Project documentation
├── docker-compose.yml       # Local infrastructure configuration
├── pnpm-workspace.yaml      # pnpm workspace configuration
└── pnpm-lock.yaml           # Dependency lockfile
```

For more details, see the [Repository Structure](../engineering/repository-structure.md) documentation.

---

## Docker Compose Services

The root `docker-compose.yml` configures:

| Service | Image | Port | Purpose |
|---|---|---|---|
| PostgreSQL | `postgres:16-alpine` | 5432 | Database |
| Redis | `redis:7-alpine` | 6379 | Cache and related services |

Both services use persistent Docker volumes and health checks.

**Start services:**

```bash
docker compose up -d
```

**Check service status:**

```bash
docker compose ps
```

**Stop services:**

```bash
docker compose down
```

**Remove services and stored volume data:**

```bash
docker compose down -v
```

Warning: The last command deletes the persistent database and Redis volume data.

---

## Environment Configuration

### Frontend

Environment file:

`apps/web/.env.local`

Example configuration:

```env
VITE_API_URL=http://localhost:3000
VITE_WS_URL=ws://localhost:3000
```

These variables are reserved for future backend integration. The initial frontend milestone runs in local mock mode.

### Backend

Environment file:

`apps/api/.env`

| Variable | Purpose |
|---|---|
| `PORT` | Backend server port |
| `HOST` | Backend host address |
| `DATABASE_URL` | PostgreSQL connection URL |
| `REDIS_URL` | Redis connection URL |
| `JWT_SECRET` | JWT signing secret |
| `JWT_EXPIRES_IN` | JWT expiration duration |
| `CORS_ORIGIN` | Allowed frontend origin |

For additional details, see [Environment Configuration](environment-configuration.md).

---

## Running Tests

Run frontend checks from the repository root:

**Type checking:**

```bash
pnpm --filter @codrawithm/web typecheck
```

**Frontend unit tests:**

```bash
pnpm --filter @codrawithm/web test
```

**Frontend end-to-end tests:**

```bash
pnpm --filter @codrawithm/web test:e2e
```

**Frontend production build:**

```bash
pnpm --filter @codrawithm/web build
```

Run backend tests:

```bash
cd apps/api
cargo test
```

---

## Common Development Commands

| Command | Purpose |
|---|---|
| `pnpm --filter @codrawithm/web dev` | Start frontend development server |
| `pnpm --filter @codrawithm/web build` | Build frontend |
| `pnpm --filter @codrawithm/web typecheck` | Check TypeScript types |
| `pnpm --filter @codrawithm/web test` | Run frontend unit tests |
| `pnpm --filter @codrawithm/web test:e2e` | Run frontend end-to-end tests |
| `cargo run` | Start backend |
| `cargo test` | Run backend tests |
| `sqlx migrate run` | Run database migrations manually |

---

## Troubleshooting

### Port already in use

On Windows:

```powershell
netstat -ano | findstr :3000
```

On macOS/Linux:

```bash
lsof -i :3000
```

Replace `3000` with the port you want to check.

### Database connection refused

- Ensure Docker Desktop is running.
- Run `docker compose ps` to check container status.
- Check the PostgreSQL connection URL in `apps/api/.env`.
- View database logs using:

```bash
docker compose logs postgres
```

### Rust build fails

Check the installed Rust version:

```bash
rustup show
```

Update the stable toolchain:

```bash
rustup update stable
```

### pnpm not found

Enable Corepack if available:

```bash
corepack enable
```

Verify the installation:

```bash
pnpm --version
```

---

## Related Documents

- [Environment Configuration](environment-configuration.md)
- [Database Migrations](database-migrations.md)
- [Repository Structure](../engineering/repository-structure.md)
- [Coding Standards](../engineering/coding-standards.md)
- [Contributing Guide](../community/contribution-guide.md)
