# Система выявления аномальных финансовых операций

Учебный исследовательский прототип (НИУ ВШЭ) для автоматизированного анализа финансовых операций, выявления отклонений от поведенческого профиля пользователя и формирования объяснимой оценки риска.

Состав команды и зоны ответственности: [TEAM.md](./TEAM.md).
- Давыдова Мария (@mariiadaavydovaa) - подсистема 3.3: оценка риска и анализ результатов.

## Стек

- Архитектура: 3 микросервиса (Database-per-Service), внутренний REST API (JSON / OpenAPI 3.0)
- Подсистема 3.2 (`services/anomaly-detector`): Go, PostgreSQL 16
- Подсистемы 3.1 и 3.3: заполняются ответственными участниками
- Инфраструктура: Docker, Docker Compose, GitHub Actions

## Установка

Требования: Git, Docker и Docker Compose v2.

```bash
git clone <URL-репозитория>
cd <папка-репозитория>
cp .env.example .env
```

## Переменные окружения

Шаблон и значения по умолчанию для локального запуска описаны в [.env.example](./.env.example). Локальный `.env` в репозиторий не коммитится.

## Запуск

```bash
docker compose up -d
```

Остановка: `docker compose down` (с очисткой томов БД: `docker compose down -v`).

## Миграции

Изменения схемы БД каждого сервиса хранятся в `services/<service>/migrations/` (для 3.2 — [services/anomaly-detector/migrations/](./services/anomaly-detector/migrations/README.md)). Ручное изменение локальной БД без миграции в репозитории запрещено.

## Запуск тестов

Для подсистемы 3.2 (`services/anomaly-detector`, после добавления Go-модуля):

```bash
cd services/anomaly-detector && go test -v -race ./...
```

## Документация и API

- Описание API и контракт OpenAPI: [docs/api/README.md](./docs/api/README.md), [docs/api/openapi.yaml](./docs/api/openapi.yaml)
- Архитектура: [docs/architecture.md](./docs/architecture.md)
- Модель данных: [docs/data-model.md](./docs/data-model.md)
