# Controles de Segurança

## Proteção de Dados

| Dado Sensível  | Medida de Proteção                          |
|----------------|---------------------------------------------|
| Senha          | Hash bcrypt (Django padrão, 12 rounds)      |
| Token JWT      | HTTPS obrigatório, curta expiração          |
| Dados pessoais | Acesso restrito por permissão               |
| Logs           | Nunca registrar senhas ou tokens            |

## CORS (django-cors-headers)

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",   # Vue dev server
    "https://seudominio.com",  # Producao
]
CORS_ALLOW_CREDENTIALS = True
```

## Validação de Input

- DRF serializers validam todos os campos de entrada
- Nunca confiar em dados do cliente — validar no backend
- Usar `bleach` se aceitar HTML do usuário
- Queries via Django ORM = proteção nativa contra SQL injection

## Auditoria e Conformidade

- [ ] Logs de autenticação (login, logout, falhas)
- [ ] Logs de operações críticas (criação, exclusão)
- [ ] Auditoria via `django-simple-history` (opcional)
- [ ] Retenção de logs: _definir período_

## Checklist de Segurança para Deploy

- [ ] DEBUG = False em produção
- [ ] SECRET_KEY em variável de ambiente (nunca no código)
- [ ] ALLOWED_HOSTS configurado
- [ ] HTTPS com certificado válido (Let's Encrypt)
- [ ] Dependências atualizadas: `pip audit` e `npm audit`
- [ ] Arquivo .env nunca commitado (.gitignore)
- [ ] Imagem Docker sem secrets hardcoded
