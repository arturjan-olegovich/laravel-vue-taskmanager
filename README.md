# Task Manager

Веб-приложение для управления личными задачами, разработанное на Laravel и Vue.js. Поддерживает аутентификацию пользователей, управление задачами и синхронизацию данных в реальном времени через WebSockets.

## Функциональность

- Регистрация и аутентификация пользователей.
- Создание, редактирование и удаление задач.
- Изменение статуса выполнения задачи.
- Разграничение доступа к пользовательским данным.
- Валидация входящих запросов.
- Синхронизация задач в реальном времени между вкладками браузера.
- Токенная аутентификация API через Laravel Sanctum.
- Управление профилем пользователя.

## Технологический стек

| Backend | Frontend | Infrastructure |
|---|---|---|
| PHP 8.4 | Vue.js 3 | Docker |
| Laravel 13 | Inertia.js 2 | Docker Compose |
| MySQL 8.0 | JavaScript | Composer |
| Eloquent ORM | Tailwind CSS | Node.js 22 |
| Laravel Sanctum | Vite | npm |
| Laravel Reverb | Laravel Echo | Git |

## Архитектура

Приложение построено на архитектуре MVC с использованием Eloquent ORM. Взаимодействие между Laravel и Vue.js реализовано через Inertia.js.

- **Models** — модели данных и связи между сущностями.
- **Controllers** — обработка запросов, валидация и бизнес-логика.
- **Events** — отправка событий при изменении задач.
- **Migrations** — управление структурой базы данных.
- **Middleware** — аутентификация и защита маршрутов.
- **Vue Components** — пользовательский интерфейс приложения.

Между пользователями и задачами реализована связь One-to-Many: один пользователь может иметь несколько задач, каждая задача принадлежит одному пользователю.

## Синхронизация в реальном времени

Для синхронизации данных используются Laravel Reverb и Laravel Echo.

При изменении задачи backend сохраняет изменения в MySQL и отправляет событие через WebSocket. Клиент получает событие и обновляет интерфейс без перезагрузки страницы.

Для каждого пользователя используется отдельный приватный канал. Доступ к каналу проверяется на стороне сервера.

## Установка и запуск

### Требования

- Git
- Docker
- Docker Compose v2

### 1. Клонирование репозитория

```bash
git clone https://github.com/arturjan-olegovich/laravel-vue-taskmanager.git
cd laravel-vue-taskmanager
```

### 2. Настройка окружения

```bash
cp .env.example .env
```

Проверьте настройки базы данных и WebSockets в файле `.env`:

```dotenv
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=secret
DB_ROOT_PASSWORD=root

BROADCAST_CONNECTION=reverb

REVERB_APP_ID=taskmanager
REVERB_APP_KEY=taskmanager-local-key
REVERB_APP_SECRET=taskmanager-local-secret

REVERB_HOST=reverb
REVERB_PORT=8080
REVERB_SCHEME=http

REVERB_SERVER_HOST=0.0.0.0
REVERB_SERVER_PORT=8080

VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST=localhost
VITE_REVERB_PORT=8080
VITE_REVERB_SCHEME=http
```

Указанные значения предназначены для локальной разработки.

### 3. Запуск backend и базы данных

```bash
docker compose up -d --build db backend
```

После завершения установки Composer-зависимостей выполните:

```bash
docker compose exec backend php artisan key:generate
docker compose exec backend php artisan migrate
```

### 4. Запуск остальных сервисов

```bash
docker compose up -d
```

Приложение будет доступно по адресу:

http://localhost:8000

Для начала работы необходимо зарегистрировать аккаунт.

## Docker

Приложение состоит из четырёх сервисов:

| Сервис | Назначение | Порт |
|---|---|---|
| backend | Laravel-приложение | 8000 |
| frontend | Vue.js и Vite | 5173 |
| db | База данных MySQL | 3306 (внутренний) |
| reverb | WebSocket-сервер | 8080 |

Для хранения данных MySQL и зависимостей используются Docker Volumes.

### Управление контейнерами

Запуск:

```bash
docker compose up -d
```

Остановка:

```bash
docker compose down
```

Просмотр состояния:

```bash
docker compose ps
```

Просмотр логов:

```bash
docker compose logs -f
```

## Маршруты приложения

### Управление задачами

Маршруты доступны аутентифицированным пользователям и используются через Inertia.js.

| Метод | Маршрут | Описание |
|---|---|---|
| GET | `/tasks` | Получение списка задач |
| POST | `/tasks` | Создание задачи |
| PATCH | `/tasks/{task}` | Обновление задачи |
| DELETE | `/tasks/{task}` | Удаление задачи |

Пользователь может просматривать и изменять только собственные задачи.

### Authentication API

API использует Laravel Sanctum для токенной аутентификации.

| Метод | Endpoint | Описание |
|---|---|---|
| POST | `/api/login` | Получение токена |
| GET | `/api/user` | Получение текущего пользователя |
| POST | `/api/logout` | Отзыв текущего токена |

Пример запроса на получение токена:

```http
POST /api/login
Content-Type: application/json
Accept: application/json
```

```json
{
    "email": "user@example.com",
    "password": "your-password"
}
```

Для защищённых API-запросов необходимо передать полученный токен в заголовке:

```http
Authorization: Bearer YOUR_TOKEN
Accept: application/json
```

## Структура проекта

```text
app/
├── Events/
├── Http/
│   ├── Controllers/
│   └── Middleware/
└── Models/

database/
├── factories/
├── migrations/
└── seeders/

resources/
└── js/
    ├── Components/
    ├── Layouts/
    └── Pages/

routes/
├── api.php
├── auth.php
├── channels.php
└── web.php

docker/
└── php/

tests/
├── Feature/
└── Unit/
```



