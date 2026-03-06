# LedgerFox API

LedgerFox is a personal finance REST API built with FastAPI. It supports user authentication, category management, expense tracking, budget creation, and monthly spending reports.

This project was built to match a resume-ready student backend project using the same themes described in the resume: Docker Compose, PostgreSQL, Redis, JWT authentication, Alembic migrations, and OpenAPI/Swagger docs. fileciteturn1file0L15-L21

## Features
- JWT-based authentication
- Expense tracking endpoints
- Budget management by month and category
- PostgreSQL persistence via SQLAlchemy
- Redis caching for monthly reports
- Alembic migrations
- Swagger UI at `/docs`
- Docker Compose setup for app + Postgres + Redis

## Project structure
```text
ledgerfox-api/
├── app/
│   ├── api/
│   ├── core/
│   ├── db/
│   ├── models/
│   ├── schemas/
│   └── services/
├── alembic/
├── tests/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Quick start
1. Copy the environment file.
```bash
cp .env.example .env
```

2. Start the containers.
```bash
docker compose up --build
```

3. Run the database migration.
```bash
docker compose exec api alembic upgrade head
```

4. Open the API docs.
```text
http://localhost:8000/docs
```

## Example flow
### Register
```bash
curl -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Sai",
    "email": "sai@example.com",
    "password": "Pass1234"
  }'
```

### Login
```bash
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sai@example.com",
    "password": "Pass1234"
  }'
```

### Create category
```bash
curl -X POST http://localhost:8000/api/v1/categories \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Groceries"}'
```

### Create expense
```bash
curl -X POST http://localhost:8000/api/v1/expenses \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Trader Joe\''s",
    "amount": 42.50,
    "expense_date": "2026-03-06",
    "category_id": 1,
    "notes": "Weekly grocery run"
  }'
```

### View monthly report
```bash
curl http://localhost:8000/api/v1/reports/monthly/2026/3 \
  -H "Authorization: Bearer <TOKEN>"
```

## Git setup
```bash
git init
git add .
git commit -m "Initial commit: LedgerFox API"
git branch -M main
git remote add origin <your-github-repo-url>
git push -u origin main
```

## Good resume-safe talking points
- Why Redis was added: cache frequently requested monthly summaries.
- Why Alembic matters: schema changes stay versioned and reproducible.
- Why Docker Compose helps: local environment becomes easy to run and share.
- Why FastAPI helps: validation and Swagger docs come out cleanly.

## Next improvements
- Add update/delete endpoints
- Add pagination and filters
- Add test database fixtures
- Add CI pipeline
- Add Kubernetes manifests for the deployment project
