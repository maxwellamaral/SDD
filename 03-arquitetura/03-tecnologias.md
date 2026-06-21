# Tecnologias e Justificativas

## Backend

| Tecnologia                      | Versão   | Finalidade                    |
|---------------------------------|----------|-------------------------------|
| Python                          | 3.12+    | Linguagem base                |
| Django                          | 5.x      | Framework web                 |
| Django REST Framework           | 3.15+    | API REST                      |
| djangorestframework-simplejwt   | latest   | Autenticação JWT              |
| drf-spectacular                 | latest   | Documentação OpenAPI/Swagger  |
| django-environ                  | latest   | Config via env vars (12-factor)|
| django-cors-headers             | latest   | CORS para frontend separado   |
| django-filter                   | latest   | Filtros na API                |
| psycopg2-binary                 | latest   | Driver PostgreSQL             |
| Celery                          | 5.x      | Tarefas assíncronas (opcional)|
| ruff                            | latest   | Linting + formatação          |
| pytest-django                   | latest   | Testes                        |
| factory-boy                     | latest   | Fixtures de teste             |

## Frontend

| Tecnologia   | Versão | Finalidade                   |
|--------------|--------|------------------------------|
| Vue.js       | 3.x    | Framework UI                 |
| Vite         | 5.x    | Build tool / dev server      |
| Vue Router   | 4.x    | Roteamento SPA               |
| Pinia        | latest | State management             |
| Axios        | latest | HTTP client com interceptors |
| ESLint       | latest | Linting                      |
| Prettier     | latest | Formatação                   |
| Vitest       | latest | Testes unitários             |
| @vue/test-utils | latest | Testes de componentes     |

## Infraestrutura

| Tecnologia            | Finalidade                         |
|-----------------------|------------------------------------|
| PostgreSQL 16         | Banco de dados principal           |
| Redis                 | Cache + filas Celery               |
| Docker + Compose      | Ambiente local e produção          |
| Nginx                 | Reverse proxy + frontend estático  |
| GitHub Actions        | CI/CD                              |

## Setup Rápido (Linux/WSL)

```bash
# Pré-requisitos
sudo apt update && sudo apt install -y python3.12 python3.12-venv python3-pip nodejs npm postgresql redis-server

# Backend
cd backend
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements/development.txt
cp .env.example .env   # preencha as variáveis
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver

# Frontend (outro terminal)
cd frontend
npm install
npm run dev

# Ou via Docker Compose
docker compose up --build
```
