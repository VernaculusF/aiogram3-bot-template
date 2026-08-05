# aiogram 3 Bot Template

Шаблон Telegram-бота на aiogram 3 с регистрацией пользователей и хранением данных в PostgreSQL. Репозиторий содержит базовую структуру приложения, миграции и конфигурацию Docker Compose для начала нового проекта.

## Возможности

- регистрация и обновление профиля через FSM;
- команды профиля и административной статистики;
- асинхронная работа с PostgreSQL через SQLAlchemy;
- миграции схемы базы данных через Alembic;
- периодические задачи через APScheduler;
- внедрение сессии базы данных через middleware.

## Стек

- Python 3.11+
- aiogram 3
- SQLAlchemy 2 и asyncpg
- PostgreSQL 16
- Alembic
- APScheduler
- Docker Compose

## Быстрый старт

Создайте новый репозиторий из шаблона, измените имя пакета и параметры проекта при необходимости. Затем настройте окружение и запустите сервисы:

```bash
cp .env.example .env
# Укажите BOT_TOKEN и BOT_ADMINS в .env
docker compose up -d postgres
docker compose run --rm bot alembic upgrade head
docker compose up --build -d bot
```

Просмотр логов:

```bash
docker compose logs -f bot
```

Локальный запуск без контейнера бота:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
alembic upgrade head
python -m app.main
```

Для локального запуска PostgreSQL должен быть доступен по параметрам из `.env`.

## Структура проекта

```text
.
├── app/
│   ├── main.py             # точка входа
│   ├── config.py           # переменные окружения
│   ├── bot/
│   │   ├── handlers/       # команды и сценарии бота
│   │   ├── middlewares/    # middleware базы данных
│   │   └── states/         # состояния FSM
│   ├── db/                 # модели, репозиторий и сессии
│   └── services/           # прикладные сервисы
├── alembic/                # окружение и версии миграций
├── tests/                  # тесты конфигурации и сервисов
├── docker-compose.yml
├── alembic.ini
└── pyproject.toml
```

## Лицензия

MIT
