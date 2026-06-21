# Backup e Recuperação

## Estratégia de Backup

| Dado               | Frequência     | Retenção  | Método               |
|--------------------|----------------|-----------|----------------------|
| PostgreSQL (dump)  | Diário 3h      | 30 dias   | pg_dump + S3         |
| Arquivos de mídia  | Semanal        | 90 dias   | rsync + S3           |
| Variáveis .env     | Cada mudança   | Permanente| Cofre seguro (1Password) |

## Comandos de Backup Manual

```bash
# Backup
pg_dump -U myuser -h localhost mydb | gzip > backup_$(date +%Y%m%d_%H%M).sql.gz

# Restaurar
gunzip -c backup_20240101_0300.sql.gz | psql -U myuser -h localhost mydb

# Via Django fixtures
python manage.py dumpdata --indent 2 > fixtures/backup.json
python manage.py loaddata fixtures/backup.json
```

## Procedimento de Recuperação (RTO: < 1h)

```
1. Provisionar novo servidor (ou restaurar snapshot)
2. Restaurar variáveis de ambiente do cofre seguro
3. Restaurar banco: pg_restore do backup mais recente
4. Aplicar migracoes pendentes: python manage.py migrate
5. Restart dos servicos (Gunicorn, Nginx, Celery)
6. Verificar health check: GET /api/v1/health/
7. Redirecionar DNS se necessário
8. Documentar incidente e RTO real
```

## Teste de Restore

- Testar restore mensalmente em ambiente de staging
- Documentar tempo real de restore
- Verificar integridade dos dados após restore
- Atualizar RTO na documentação se necessário
