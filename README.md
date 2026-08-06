# aiogram 3 Bot Template

A Telegram bot template based on aiogram 3 with user registration and PostgreSQL storage. The repository provides an application structure, database migrations, and a Docker Compose configuration for starting a new project.

## Features

- Register and update user profiles through FSM flows.
- Provide profile commands and administrative statistics.
- Access PostgreSQL asynchronously with SQLAlchemy.
- Manage database schema migrations with Alembic.
- Run scheduled tasks with APScheduler.
- Inject database sessions through middleware.

## Stack

- Python 3.11+
- aiogram 3
- SQLAlchemy 2 and asyncpg
- PostgreSQL 16
- Alembic
- APScheduler
- Docker Compose

## Quick start

Create a new repository from the template and adjust the package name and project settings as needed. Configure the environment and start the services:

```bash
cp .env.example .env
# Set BOT_TOKEN and BOT_ADMINS in .env
docker compose up -d postgres
docker compose run --rm bot alembic upgrade head
docker compose up --build -d bot
```

View the logs:

```bash
docker compose logs -f bot
```

Run locally without the bot container:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
alembic upgrade head
python -m app.main
```

For local execution, PostgreSQL must be available with the connection settings defined in `.env`.

## Project structure

```text
.
├── app/
│   ├── main.py             # Entry point
│   ├── config.py           # Environment settings
│   ├── bot/
│   │   ├── handlers/       # Bot commands and flows
│   │   ├── middlewares/    # Database middleware
│   │   └── states/         # FSM states
│   ├── db/                 # Models, repository, and sessions
│   └── services/           # Application services
├── alembic/                # Migration environment and revisions
├── tests/                  # Configuration and service tests
├── docker-compose.yml
├── alembic.ini
└── pyproject.toml
```

## License

MIT
