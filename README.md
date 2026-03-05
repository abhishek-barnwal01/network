# Unilever Network Visibility Portal

A central portal for managing network visibility across all Unilever product categories.

- **Frontend**: React + TypeScript, Vite, TanStack Query, shadcn/ui
- **Backend**: Python 3.12 + FastAPI (uvicorn)
- **Database**: PostgreSQL 16

## Running with Docker

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

### Quick Start

```bash
docker compose up --build
```

This starts three services:

| Service      | URL                    | Description                        |
| ------------ | ---------------------- | ---------------------------------- |
| **Frontend** | http://localhost:3000   | React/Vite app served via Nginx    |
| **Backend**  | http://localhost:8001   | Python/FastAPI API server          |
| **Database** | localhost:5433          | PostgreSQL 16 (Alpine)             |

The database is automatically seeded with sample data on first startup.

### Stopping

```bash
# Stop all services
docker compose down

# Stop and remove the database volume (full reset)
docker compose down -v
```

### Rebuilding

If you change source code, rebuild with:

```bash
docker compose up --build
```

### Environment Variables

| Variable              | Default                                                    | Description                              |
| --------------------- | ---------------------------------------------------------- | ---------------------------------------- |
| `VITE_API_BASE_URL`   | `http://localhost:8001`                                    | Backend URL used by the frontend build   |
| `DATABASE_URL`        | `postgresql://unilever:unilever123@db:5432/network_insight`| PostgreSQL connection string for backend |

These are pre-configured in `docker-compose.yml` for local development.
