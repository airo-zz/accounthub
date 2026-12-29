# AccountHUB

Панель управления и автоматизация для продавца на маркетплейсах FunPay и GGSel.

## Описание

AccountHUB — веб-приложение, которое позволяет продавцу управлять заказами, лотами и автоматизировать работу с покупателями через единый интерфейс. Включает веб-панель, Telegram-бот и клиентского агента.

## Технологический стек

| Слой | Технологии |
|------|-----------|
| Бэкенд | Python, FastAPI, SQLModel, SQLite |
| Фронтенд | React (CDN), единый SPA (index.html) |
| Telegram | python-telegram-bot |
| Деплой | Docker, Docker Compose, GitHub Actions |

## Структура репозитория

```
accounthub/
├── src/
│   ├── backend/     # FastAPI приложение, API, бизнес-логика
│   ├── frontend/    # Веб-панель (SPA)
│   └── bot/         # Telegram-бот
├── docker/          # Dockerfile и конфигурации
├── docs/            # Документация и план разработки
└── README.md
```

## Разработка

```bash
python -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn sqlmodel python-multipart itsdangerous bcrypt aiohttp pyjwt
uvicorn src.backend.main:app --reload --port 8000
```

## Sprint Plan

Подробный план спринтов: [docs/sprint-plan.md](docs/sprint-plan.md)
