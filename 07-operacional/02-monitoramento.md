# Monitoramento e Alertas

## Métricas Essenciais

| Métrica                 | Ferramenta Sugerida      | Alerta          |
|-------------------------|--------------------------|-----------------|
| Uptime                  | UptimeRobot / Pingdom    | < 99%           |
| Tempo de resposta API   | Sentry Performance       | P95 > 500ms     |
| Taxa de erros (5xx)     | Sentry                   | > 1%            |
| CPU/Memória servidor    | Prometheus + Grafana     | > 80%           |
| Conexões PostgreSQL     | pg_stat / Grafana        | > 80% do pool   |
| Espaço em disco         | cron + alerta            | > 85%           |

## Logging Django

```python
# settings/base.py
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'console': {'class': 'logging.StreamHandler'},
        'file': {
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': 'logs/django.log',
            'maxBytes': 10 * 1024 * 1024,
            'backupCount': 5,
        },
    },
    'root': {
        'handlers': ['console', 'file'],
        'level': 'INFO',
    },
    'loggers': {
        'django': {'level': 'WARNING'},
        'apps': {'level': 'DEBUG' if DEBUG else 'INFO', 'propagate': True},
    },
}
```

## Sentry (Recomendado para produção)

```python
# settings/production.py
import sentry_sdk
sentry_sdk.init(
    dsn=env('SENTRY_DSN'),
    traces_sample_rate=0.1,
    send_default_pii=False,
)
```

```javascript
// frontend/src/main.js
import * as Sentry from "@sentry/vue"
Sentry.init({
  app,
  dsn: import.meta.env.VITE_SENTRY_DSN,
  tracesSampleRate: 0.1,
})
```
