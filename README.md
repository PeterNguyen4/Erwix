# Erwix

An app to automatically journal and analyze trades.

Build strategies with plain text, test them, then grade trade performance based on playbook.

## Stack

- Frontend: Next.js, TypeScript, Tailwind
- Backend: Python, FastAPI
- AI: LangGraph, Voyage embeddings
- Data: Postgres + pgvector, Redis (rate limiting)

## Architecture

![Erwix architecture](docs/architecture.svg)

## Setup

Configure Alpaca paper trading keys (free at <https://alpaca.markets>).

### Database

```bash
docker compose up -d
```

### Backend

```bash
cd backend
cp ../.env.example .env
python -m venv .venv && source .venv/Scripts/activate
pip install -e ".[dev]"
alembic upgrade head
uvicorn app.main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Tests

```bash
cd backend && pytest
```
