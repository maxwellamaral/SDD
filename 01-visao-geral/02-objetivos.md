# Objetivos do Sistema

## Objetivos de Negócio

| # | Objetivo | Métrica de Sucesso |
|---|----------|--------------------|
| O1 | _Ex: Reduzir tempo de processamento de pedidos_ | _Ex: de 2h para < 15min_ |
| O2 | | |
| O3 | | |

## Objetivos Técnicos

- [ ] API RESTful versionada e documentada (DRF + drf-spectacular/Swagger)
- [ ] Frontend SPA desacoplado consumindo a API
- [ ] Cobertura de testes >= 80% (backend), componentes críticos (frontend)
- [ ] Tempo de resposta API < 300ms no percentil 95
- [ ] Deploy automatizado via CI/CD

## Requisitos de Alto Nível

1. Autenticação de usuários com JWT (djangorestframework-simplejwt)
2. CRUD completo das entidades principais via API REST
3. Interface Vue.js responsiva e acessível
4. Exportação de dados em CSV/PDF (quando aplicável)

## Restrições e Premissas

### Restrições
- Budget de infra: _preencha_
- Prazo: _preencha_
- Equipe: _preencha_

### Premissas
- Usuários terão acesso à internet e browser moderno
- PostgreSQL disponível no ambiente de produção
- Python 3.12+ e Node.js 20+ disponíveis no ambiente de desenvolvimento
