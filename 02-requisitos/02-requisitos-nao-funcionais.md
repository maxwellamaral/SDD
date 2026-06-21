# Requisitos Não Funcionais

## Performance

| ID      | Requisito                                        | Meta       |
|---------|--------------------------------------------------|------------|
| RNF-001 | Tempo de resposta da API (P95)                   | < 300ms    |
| RNF-002 | Tempo de carregamento inicial do frontend (LCP)  | < 2.5s     |
| RNF-003 | Throughput mínimo da API                         | 100 req/s  |
| RNF-004 | Suporte a usuários simultâneos                   | _preencha_ |

## Disponibilidade e Confiabilidade

| ID      | Requisito                     | Meta   |
|---------|-------------------------------|--------|
| RNF-010 | Uptime do sistema             | 99.5%  |
| RNF-011 | RTO (Recovery Time Objective) | < 1h   |
| RNF-012 | RPO (Recovery Point Objective)| < 24h  |

## Segurança

| ID      | Requisito                                                            |
|---------|----------------------------------------------------------------------|
| RNF-020 | Senhas armazenadas com hash bcrypt (Django padrão)                   |
| RNF-021 | Comunicação exclusivamente via HTTPS (TLS 1.2+)                      |
| RNF-022 | Tokens JWT com expiração máxima de 15min (access)                    |
| RNF-023 | Rate limiting nas rotas de autenticação (max 5 tentativas/min)       |
| RNF-024 | Headers de segurança: HSTS, CSP, X-Frame-Options                     |

## Manutenibilidade

| ID      | Requisito                                              |
|---------|--------------------------------------------------------|
| RNF-030 | Cobertura de testes unitários >= 80% no backend        |
| RNF-031 | Testes de componentes Vue.js para fluxos críticos      |
| RNF-032 | Documentação automática da API via drf-spectacular     |
| RNF-033 | Linting obrigatório: ruff (Python), ESLint (Vue/JS)    |

## Compatibilidade

| ID      | Requisito                                                           |
|---------|---------------------------------------------------------------------|
| RNF-040 | Frontend compatível com Chrome, Firefox, Edge (últimas 2 versões)  |
| RNF-041 | Interface responsiva (mobile-first)                                 |
| RNF-042 | API versionada (/api/v1/)                                           |
