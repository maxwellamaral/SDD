# Autenticação e Autorização

## Estratégia JWT (djangorestframework-simplejwt)

| Token   | Expiração  | Armazenamento Frontend                         |
|---------|------------|------------------------------------------------|
| Access  | 15 minutos | Memória (Pinia state — protege contra XSS)     |
| Refresh | 7 dias     | localStorage (via pinia-plugin-persistedstate) |

## Configuração SimpleJWT

```python
from datetime import timedelta

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=15),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
    'ROTATE_REFRESH_TOKENS': True,
    'BLACKLIST_AFTER_ROTATION': True,
    'ALGORITHM': 'HS256',
    'AUTH_HEADER_TYPES': ('Bearer',),
}
```

## Níveis de Permissão

| Role  | Permissões                               |
|-------|------------------------------------------|
| admin | Acesso total, incluindo Django Admin     |
| user  | CRUD nos próprios recursos               |

## Django Security Settings

```python
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SECURE   = True
CSRF_COOKIE_SECURE      = True
SECURE_BROWSER_XSS_FILTER    = True
SECURE_CONTENT_TYPE_NOSNIFF  = True
X_FRAME_OPTIONS              = 'DENY'
SECURE_HSTS_SECONDS          = 31536000
```

## Rate Limiting (DRF Throttling)

```python
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '20/minute',
        'user': '200/minute',
    }
}
```
