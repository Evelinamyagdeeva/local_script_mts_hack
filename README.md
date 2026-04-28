# LocalScript Agent

AI-агент для генерации Lua-кода из естественного языка. Работает полностью локально — без внешних AI-сервисов и облачных зависимостей.

## Почему это круто

- **100% локально** — использует Ollama (llama3.2:3b), ничего не уходит в облако
- **Три режима работы** — PLAN (анализ и планирование), BUILD (генерация кода), REVIEW (многоуровневая проверка)
- **RAG-система** — ChromaDB + sentence-transformers для поиска похожих примеров и снижения галлюцинаций
- **4-уровневая валидация** — синтаксис, качество кода, логика, безопасность
- **Sandbox-выполнение** — тестирование кода в изолированной среде
- **VRAM-эффективный** — укладывается в 8GB видеопамяти

## Структура проекта

```
task-repo/
├── backend/               # FastAPI + Python
│   ├── src/
│   │   ├── llm/          # Ollama интеграция
│   │   ├── pipeline/     # PLAN, BUILD, REVIEW пайплайны
│   │   ├── rag/          # ChromaDB + embeddings
│   │   ├── validators/   # 4 уровня валидации
│   │   ├── security/     # Guardrails, sandbox, permissions
│   │   ├── storage/      # SQLite + сессии
│   │   └── api/          # REST + WebSocket endpoints
│   └── config/           # System prompts, RAG examples
├── frontend/             # React + TypeScript + Zustand
│   └── src/
│       ├── components/   # Chat, Settings, ProjectSelector
│       ├── hooks/        # WebSocket, Session, Config
│       └── services/     # API клиент
└── docker-compose.yml   # Запуск всех сервисов
```

## Быстрый старт

```bash
# Запуск через Docker
docker-compose up -d

# Или ручная установка
# см. local.md для деталей
```

## Требования

- Docker + Docker Compose
- или Python 3.10+ + Node.js 18+
- Ollama с llama3.2:3b

## Ключевые возможности

| Возможность | Реализация |
|-------------|------------|
| Генерация Lua | llama3.2:3b через Ollama |
| Контекстное обучение | RAG (ChromaDB + all-MiniLM) |
| Валидация | Lua parser → Linter → Logic → Security |
| Безопасность | Prompt injection detection, sandbox |