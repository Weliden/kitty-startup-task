# Котики в мир 🐱

Стартап для получения случайных изображений котиков!

## Структура проекта

```
.
├── backend/                # Frontend приложение (TypeScript/Express)
│   ├── Dockerfile
│   ├── backend.py
│   └── requirements.txt
├── frontend/               # Backend приложение (Python/Flask)
│   ├── Dockerfile
│   ├── frontend.ts
│   ├── index.jade
│   ├── package.json
│   └── tsconfig.json
├── nginx/                  # Nginx конфигурация
│   ├── Dockerfile
│   └── nginx.conf
├── docker-compose.yml      # Docker Compose конфигурация
├── README.md
└── .gitignore
```

## Запуск проекта

### Требования
- Docker
- Docker Compose

### Инструкция по запуску

1. Соберите образы:
```bash
docker-compose build
```

2. Запустите все сервисы:
```bash
docker-compose up
```

3. Откройте в браузере:
```
http://localhost
```

## Архитектура

- **Nginx** (порт 80) - обратный прокси, единственная точка входа
- **Frontend** (порт 3000) - доступен только внутри Docker сети
- **Backend** (порт 3001) - доступен только внутри Docker сети

Все сервисы общаются через внутреннюю Docker сеть `kitty-network`.

## API

- `GET /` - главная страница с изображением котика
- `GET /cat_get` - получение URL изображения котика от внешнего API

