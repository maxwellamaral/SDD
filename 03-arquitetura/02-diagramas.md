# Diagramas

## Sequência — Autenticação JWT

```
Usuário       Vue.js (SPA)        Django API        PostgreSQL
  |               |                    |                 |
  |--- login ---->|                    |                 |
  |               |-- POST /auth/login>|                 |
  |               |                    |-- SELECT user ->|
  |               |                    |<-- user data ---|
  |               |<-- {access, refresh}|                |
  |<-- dashboard--|                    |                 |
```

## Sequência — Refresh de Token

```
Vue.js (SPA)        Axios Interceptor      Django API
  |                       |                    |
  |-- request expirado -->|                    |
  |                       |-- POST /auth/refresh>|
  |                       |<-- novo accessToken--|
  |                       |-- retry original -->|
  |<-- resposta ok -------|<-- 200 OK ----------|
```

## Componentes Vue.js

```
App.vue
├── RouterView
│   ├── LoginView.vue
│   │   └── LoginForm.vue
│   ├── DashboardView.vue
│   │   ├── StatsCard.vue
│   │   └── DataTable.vue
│   └── [SuaView].vue
└── AppLayout.vue
    ├── NavBar.vue
    └── SideMenu.vue
```

## Implantação (Produção)

```
Internet
   |
   v
[Nginx / Reverse Proxy]
   |-- / -------> serve frontend (dist/ estático)
   |-- /api/ ---> proxy para Gunicorn (Django)
                       |
                  [Gunicorn workers]
                       |
                  [Django App]
                  /          \
        [PostgreSQL]        [Redis]
                              |
                        [Celery Worker]
```
