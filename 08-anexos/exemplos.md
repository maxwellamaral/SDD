# Exemplos e Referências

## Comandos Úteis

```bash
# === Django ===
python manage.py startapp nome_da_app          # Nova app
python manage.py makemigrations                # Gerar migrações
python manage.py migrate                       # Aplicar migrações
python manage.py shell_plus                    # Shell interativo (django-extensions)
python manage.py createsuperuser              # Admin user
python manage.py collectstatic                # Coletar estáticos
python manage.py spectacular --file schema.yml # Gerar schema OpenAPI

# Testes
pytest                                         # Todos os testes
pytest apps/users/ -v                         # Testes de uma app
pytest --cov=apps --cov-report=html           # Com relatório de cobertura
ruff check .                                  # Linting
ruff format .                                 # Formatação automática

# === Vue.js ===
npm run dev          # Dev server (Vite) - http://localhost:5173
npm run build        # Build de producao (dist/)
npm run preview      # Preview do build
npm run test         # Vitest
npm run lint         # ESLint
npm run lint:fix     # ESLint com auto-fix

# === Docker ===
docker compose up --build    # Subir tudo
docker compose up -d         # Em background
docker compose logs -f       # Ver logs
docker compose exec backend bash  # Shell no container
docker compose down -v       # Parar e remover volumes
```

## Referências Externas

| Recurso         | URL                                              |
|-----------------|--------------------------------------------------|
| Django Docs     | https://docs.djangoproject.com                   |
| DRF Docs        | https://www.django-rest-framework.org            |
| SimpleJWT       | https://django-rest-framework-simplejwt.readthedocs.io |
| drf-spectacular | https://drf-spectacular.readthedocs.io           |
| Vue.js 3        | https://vuejs.org                                |
| Pinia           | https://pinia.vuejs.org                          |
| Vue Router      | https://router.vuejs.org                         |
| Vite            | https://vitejs.dev                               |
| Vitest          | https://vitest.dev                               |
| pytest-django   | https://pytest-django.readthedocs.io             |

## Padrões de Código

- Backend: PEP 8 via `ruff check` + `ruff format`
- Frontend: Vue Style Guide + ESLint
- Commits: Conventional Commits
  - `feat:` nova funcionalidade
  - `fix:` correção de bug
  - `docs:` documentação
  - `test:` testes
  - `refactor:` refatoração
  - `chore:` tarefas de manutenção
- PRs: obrigatoriamente passam no CI antes do merge
