# Visão Arquitetural

## Estilo Arquitetural

**SPA + API REST com separação de camadas**

- Frontend Vue.js (SPA) se comunica exclusivamente com o Backend via API REST JSON
- Backend Django expõe a API via Django REST Framework
- Banco de dados PostgreSQL acessado apenas pelo backend
- Redis usado para cache e filas de tarefas (Celery, quando necessário)

## Diagrama de Alto Nível (C1 — System Context)

```
+------------------------------------------------------------+
|                    USUÁRIO (Browser)                       |
|                  Vue.js 3 SPA (Vite)                       |
|          Pinia (state) | Vue Router | Axios                |
+-----------------------------+------------------------------+
                              | HTTPS / REST JSON
                              | JWT nos headers
                              v
+------------------------------------------------------------+
|                  BACKEND Django 5.x                        |
|     Django REST Framework | SimpleJWT | Celery             |
|  +-----------+  +----------+  +----------------------+    |
|  |  Auth     |  |  API     |  |  Background Tasks    |    |
|  |  (JWT)    |  | /api/v1/ |  |  (Celery + Redis)    |    |
|  +-----------+  +----------+  +----------------------+    |
+--------+-----------------------------+-----------------+---+
         |                            |
         v                            v
+------------------+       +------------------+
|  PostgreSQL 16   |       |     Redis        |
|  (dados)         |       |  (cache/filas)   |
+------------------+       +------------------+
```

## Estrutura de Diretórios

### Backend Django

```
backend/
├── config/
│   ├── settings/
│   │   ├── base.py
│   │   ├── development.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
├── apps/
│   ├── users/
│   ├── [app_principal]/
│   └── common/
├── manage.py
└── requirements/
    ├── base.txt
    ├── development.txt
    └── production.txt
```

### Frontend Vue.js

```
frontend/
├── src/
│   ├── assets/
│   ├── components/
│   ├── views/
│   ├── router/
│   ├── stores/
│   ├── services/
│   ├── composables/
│   └── main.js
├── public/
├── vite.config.js
└── package.json
```

## Decisões Arquiteturais (ADRs)

| ADR     | Decisão              | Alternativa Considerada | Justificativa                          |
|---------|----------------------|-------------------------|----------------------------------------|
| ADR-001 | DRF para API REST    | GraphQL                 | Menor complexidade, equipe familiar    |
| ADR-002 | JWT via SimpleJWT    | Sessions + Cookies      | Stateless, melhor para SPA             |
| ADR-003 | Pinia para state     | Vuex                    | API mais simples, melhor TS support    |
| ADR-004 | PostgreSQL           | MySQL                   | Melhor suporte a JSON, full-text search|
