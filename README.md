# LocalScript Agent

Локальный AI-агент, который по описанию на естественном языке пишет Lua-код. Модель крутится через [Ollama](https://ollama.com) на своей машине: запросы не уходят во внешние AI-сервисы.

Интерфейс — чат на React. Бэкенд — FastAPI: планирование, генерация, проверка кода и сессии.

## Что умеет

- **PLAN** — разбирает задачу, при необходимости задаёт уточняющие вопросы и собирает план.
- **BUILD** — генерирует Lua и прогоняет проверки. При ошибке повторяет попытку (до 2 раз в режиме `full`).
- **REVIEW** — отдельно проверяет готовый код: полнота, типы, логика, зависимости, безопасность.
- Два режима пайплайна: `full` и `simplified`.
- Поиск похожих примеров через RAG (ChromaDB + `all-MiniLM-L6-v2`), чтобы модель опиралась на известные сниппеты.
- Проверки кода: синтаксис Lua (через `lupa`, с запасным путём без неё), линтер, логика, security-guardrails и песочница.
- Чат по WebSocket, история сессий в SQLite, настройки модели и пайплайна в UI.

Модель по умолчанию: `llama3.2:3b-instruct-q4_K_M`. Контекст — 4096 токенов, ответ — до 256. Ориентир по памяти — около 8 ГБ VRAM.

## Структура

```
task-repo/
├── backend/                 # FastAPI
│   ├── src/
│   │   ├── llm/             # клиент Ollama
│   │   ├── pipeline/        # PLAN, BUILD, REVIEW
│   │   ├── rag/             # эмбеддинги и векторное хранилище
│   │   ├── validators/      # синтаксис, линтер, логика, security
│   │   ├── security/        # guardrails, sandbox, права
│   │   ├── storage/         # SQLite и сессии
│   │   └── api/             # REST и WebSocket
│   └── config/              # системные промпты и RAG-примеры
├── frontend/                # React + TypeScript + Zustand + Tailwind
│   └── src/
│       ├── pages/           # дашборд, чат, настройки
│       ├── components/
│       └── services/        # HTTP-клиент
└── docker-compose.yml       # Ollama + backend + frontend
```

Страницы UI: `/` (дашборд), `/chat` и `/chat/:sessionId`, `/settings`.

## Требования

- Docker и Docker Compose с NVIDIA GPU (сервис Ollama в compose резервирует одну видеокарту), **или**
- Python 3.10+, Node.js 18+ и отдельно установленный Ollama
- Модель `llama3.2:3b-instruct-q4_K_M`

Для RAG и проверки Lua дополнительно ставятся `sentence-transformers`, `torch`, `chromadb` и `lupa`. Без них API стартует, эмбеддинги и исполнение Lua через `lupa` просто недоступны.

## Запуск через Docker

Из каталога `task-repo`:

```bash
docker compose up -d --build
```

Фронтенд при сборке копирует `frontend/.env`. Если файла нет, создайте его до сборки:

```bash
printf 'VITE_API_URL=http://localhost:8000\nVITE_WS_URL=ws://localhost:8000\n' > frontend/.env
```

После старта контейнеров скачайте модель внутрь Ollama:

```bash
docker exec -it ollama ollama pull llama3.2:3b-instruct-q4_K_M
```

Откройте интерфейс на [http://localhost:3000](http://localhost:3000). API — [http://localhost:8000](http://localhost:8000), Ollama — порт `11434`.

## Запуск без Docker

1. Поднимите Ollama и скачайте модель:

```bash
ollama pull llama3.2:3b-instruct-q4_K_M
```

2. Бэкенд:

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=. uvicorn src.main:app --host 0.0.0.0 --port 8000
```

3. Фронтенд, в другом терминале:

```bash
cd frontend
npm install
npm run dev
```

`frontend/.env` (не коммитится):

```
VITE_API_URL=http://localhost:8000
VITE_WS_URL=ws://localhost:8000
```

Если переменных нет, фронтенд всё равно ходит на `http://localhost:8000`.

## API

| Метод | Путь | Назначение |
|-------|------|------------|
| GET | `/` , `/health` | статус сервиса |
| POST | `/api/chat/message` | сообщение в чат |
| GET / DELETE | `/api/chat/history/{session_id}` | история сессии |
| WS | `/api/chat/ws/{session_id}` | поток ответа |
| POST | `/api/generate/code` | генерация кода |
| POST | `/api/review/` | ревью кода |
| POST / GET | `/api/session/create`, `/api/session/list`, `/api/session/{id}` | сессии |
| POST / GET | `/api/config/set`, `/api/config/get` | настройки |

Хост Ollama, имя модели, температура, глубина RAG и режим пайплайна задаются переменными окружения бэкенда (см. `backend/src/config.py`) или через `/api/config/set`. Файл `config/app.env` подхватывается автоматически, если он есть.
