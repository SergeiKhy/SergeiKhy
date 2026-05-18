# 👋 Привет, я Сергей Хижняк
## 🚀 Go Backend Developer

Разрабатываю высоконагруженные backend-сервисы с фокусом на **чистую архитектуру**, **производительность** и **поддерживаемость**. Прошел интенсивную практику в Yandex Practicum. Пишу код, который легко масштабировать, и всегда несу полную ответственность за качество и дедлайны.

### 🛠 Tech Stack
- **Языки:** `Go` | `SQL`
- **Фреймворки:** `Gin` | `Fiber` | `testify` | `Swagger`
- **Базы данных:** `PostgreSQL` | `SQLite` | `Redis`
- **DevOps & Инструменты:** `Docker` | `Docker Compose` | `Git` | `CI/CD` | `Linux`
- **Архитектура & Практики:** `Clean Architecture` | `REST API` | `JWT/OAuth` | `Микросервисы` | `ООП` | `Алгоритмы и структуры данных` | `Concurrency` | `Rate Limiting`

---

### 📂 Избранные проекты

#### 🔗 [URL Shortener Service](https://github.com/SergeiKhy/url-shortener)
> Высокопроизводительный сервис сокращения ссылок с аналитикой кликов.
- **Стек:** Go, Gin, PostgreSQL, Redis, Docker, testify, Swagger
- **Ключевые решения:**
  - ⚡ Асинхронный сбор статистики через **Worker Pool** (3 воркера, буфер 1000)
  - 🛡️ Внедрен **Rate Limiting** (Token Bucket) + кэширование в Redis
  - 🧪 Бизнес-логика покрыта unit-тестами (`testify`), настроен CI/CD и автодокументация
  - 🐳 Инфраструктура разворачивается одной командой через `docker-compose` (PostgreSQL 15, Redis 7)

*(Сюда буду добавлять новые проекты по мере развития)*

---
