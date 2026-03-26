# checkin-project

Monorepo inicial do sistema de inscricao voluntaria com:

- `backend/`: API base com FastAPI
- `frontend/`: app base com React + Vite
- `docker-compose.yml`: orquestracao local de API, frontend e PostgreSQL

## Como subir com Docker

```bash
docker compose up --build
```

## Endpoints/Telas iniciais

- API healthcheck: `http://localhost:8000/health`
- Frontend: `http://localhost:5173`
