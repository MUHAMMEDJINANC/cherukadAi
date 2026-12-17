# CherukadAI — Multi-Tenant AI Orchestration Platform

![Conceptual CherukadAI platform architecture](docs/cover.png)

An in-development AI platform structured as a modular monolith. It combines a FastAPI backend, Next.js frontend, relational storage and asynchronous worker infrastructure, with a design intended to support configurable AI-powered products.

**Status:** Development scaffold and architecture design. Not a verified production deployment.

## Engineering focus

- Versioned FastAPI application and domain modules
- Next.js / React / TypeScript web application
- Async SQLAlchemy, Alembic migrations and PostgreSQL
- Redis cache / broker and Celery background workers
- Docker Compose local development environment
- Architecture planning for multi-tenancy, RBAC, workflow orchestration, approvals, audit, provider integration and product catalogs

The architecture document describes proposed capabilities; it should not be interpreted as proof that every design is implemented or tested.

## Conceptual system layout

```mermaid
flowchart LR
  UI[Next.js web application] --> API[FastAPI API]
  API --> Domain[Domain modules]
  Domain --> DB[(PostgreSQL)]
  Domain --> Redis[(Redis)]
  Redis --> Worker[Celery workers]
  Worker --> DB
```

## Repository Layout

- `backend/` - FastAPI API, domain modules, SQLAlchemy models, Alembic migrations, and Celery workers.
- `frontend/` - Next.js application using React, TypeScript, Tailwind, and shared UI components.
- `docker-compose.yml` - PostgreSQL, Redis, API, worker, and frontend services.
- `ARCHITECTURE.md` - Platform architecture and design boundaries.

## Configuration

Copy the example environment file and provide local values:

```text
.env.example -> .env
```

Never commit `.env` files or provider credentials. Only example configuration files are tracked.

## Run With Docker Compose

```bash
docker compose up --build
```

The services are available at:

- Frontend: http://localhost:3000
- API: http://localhost:8000
- API documentation: http://localhost:8000/api/v1/docs

Apply database migrations when starting an existing local database:

```bash
cd backend
alembic upgrade head
```

## Run Locally

### Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt
alembic upgrade head
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Tests

Backend tests:

```bash
cd backend
pytest
```

Frontend tests and lint:

```bash
cd frontend
npm test
npm run lint
```

## Design documentation

Read [ARCHITECTURE.md](ARCHITECTURE.md) for planned module boundaries, security considerations and workflow design. Do not commit environment files or real provider credentials. Run and verify the local environment before describing a feature as production-ready.
