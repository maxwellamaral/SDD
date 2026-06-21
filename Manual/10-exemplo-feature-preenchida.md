# 10) Exemplo de Feature Preenchida (referência completa)

> Exemplo baseado no template `09-template-feature.md`, com dados fictícios porém tecnicamente plausíveis.

## Quando usar este arquivo

Use como benchmark de qualidade para validar se uma nova feature está detalhada o suficiente.

---

## 1. Identificação da feature

- **Nome da feature:** Exportação de pedidos em CSV
- **Código/Tag (opcional):** FEAT-REL-CSV-001
- **Responsável técnico:** Maria Silva (Backend)
- **PM/PO responsável:** João Oliveira
- **Data de criação:** 2026-06-21
- **Status:** Em validação

## 2. Contexto de negócio

- **Problema atual (As-Is):** o time operacional exporta pedidos manualmente via consultas ad hoc no banco, levando 30 a 45 minutos por relatório.
- **Solução proposta (To-Be):** disponibilizar endpoint/API para geração de CSV filtrado por período/status, com processamento assíncrono.
- **Usuários impactados:** analistas operacionais, supervisores e equipe financeira.
- **Valor esperado para o negócio:** redução drástica de tempo operacional e diminuição de erros manuais.

## 3. Objetivos mensuráveis

| Objetivo | Métrica atual | Meta | Prazo |
|---|---:|---:|---|
| O1 Reduzir tempo de geração de relatório | 30-45 min | < 2 min | 30 dias após release |
| O2 Melhorar confiabilidade dos dados | ~8% retrabalho manual | < 1% retrabalho | 45 dias após release |

## 4. Escopo

### Dentro do escopo
- Exportar pedidos para CSV com filtros por data, status e cliente.
- Notificar usuário quando o arquivo estiver pronto para download.

### Fora do escopo
- Exportação em PDF/XLSX.
- Agendamento recorrente de exportações.

## 5. Requisitos funcionais (RF)

| ID | Descrição | Prioridade (Must/Should/Could/Won't) | Critério de aceite |
|---|---|---|---|
| RF-101 | Usuário autenticado pode solicitar exportação de pedidos em CSV com filtros | Must | Retorna `202 Accepted` com ID do job |
| RF-102 | Sistema processa exportação em background e armazena arquivo temporário | Must | Job finaliza com status `completed` |
| RF-103 | Usuário consulta status da exportação e baixa arquivo quando disponível | Must | Download retorna `200` para dono da exportação |
| RF-104 | Sistema expira arquivo exportado após 24h | Should | Após 24h, download retorna `410 Gone` |

## 6. Requisitos não funcionais (RNF)

| ID | Categoria | Requisito | Meta |
|---|---|---|---|
| RNF-101 | Performance | Processar exportação de até 10.000 registros | < 20s (P95) |
| RNF-102 | Disponibilidade | Endpoint de solicitação de exportação disponível | 99.5% mensal |
| RNF-103 | Segurança | Apenas dono pode consultar/baixar exportação | 100% bloqueio de acesso indevido |

## 7. Regras de negócio (RN)

| ID | Regra | Onde implementar |
|---|---|---|
| RN-101 | Usuário só pode exportar pedidos pertencentes ao seu tenant/conta | `permissions.py` + `get_queryset()` |
| RN-102 | Limite de 5 exportações por usuário por hora | throttling + `services.py` |
| RN-103 | Arquivo de exportação expira em 24h | `tasks.py` (cleanup agendado) |

## 8. Impacto arquitetural

- **Módulos afetados:** `apps/orders`, `apps/reports`, frontend `services`/`stores`.
- **Novo componente?** Não (reuso de Celery + Redis já existentes)
- **Mudança em banco?** Sim (nova tabela `report_exports`)
- **Dependência externa?** Não
- **ADR necessária?** Sim (ADR-005: exportação assíncrona)

### Decisão técnica (resumo)

- **Decisão:** geração assíncrona com Celery e armazenamento temporário com metadados no PostgreSQL.
- **Alternativas consideradas:** geração síncrona na requisição HTTP; exportação client-side.
- **Justificativa:** melhor experiência do usuário, menor risco de timeout e maior controle operacional.

## 9. Design detalhado

### 9.1 Modelo de dados

- Entidades alteradas/criadas: `ReportExport`
- Campos novos: `id`, `owner_id`, `filters_json`, `status`, `file_path`, `expires_at`, `created_at`, `updated_at`
- Índices necessários: `(owner_id, status)`, `expires_at`
- Migração: criação da tabela + índice composto

### 9.2 Contratos de API

| Método | Endpoint | Request | Response sucesso | Response erro |
|---|---|---|---|---|
| POST | `/api/v1/reports/orders/export/` | `{ "start_date": "2026-06-01", "end_date": "2026-06-21", "status": ["paid"] }` | `202 { "job_id": "uuid", "status": "queued" }` | `400`, `401`, `429` |
| GET | `/api/v1/reports/orders/export/{job_id}/` | - | `200 { "status": "processing|completed|failed", "download_url": "..." }` | `404`, `403` |
| GET | `/api/v1/reports/orders/export/{job_id}/download/` | - | `200 text/csv` | `403`, `404`, `410` |

### 9.3 Fluxo principal

1. Frontend envia `POST` com filtros.
2. Backend valida payload e cria job `queued`.
3. Worker Celery processa, gera CSV e marca `completed`.
4. Usuário consulta status e realiza download.

### 9.4 Fluxos alternativos/falha

- Falha A: payload inválido -> `400` com detalhes por campo.
- Falha B: job expirado -> `410 Gone`.
- Falha C: usuário tenta acessar job de outro usuário -> `403 Forbidden`.

## 10. Segurança e conformidade

- **Autorização (quem pode fazer o quê):** usuário autenticado cria exportação; somente dono consulta/baixa.
- **Validação de entrada:** datas válidas, range máximo de 90 dias, status permitido.
- **Rate limit necessário:** Sim (5 solicitações/hora por usuário).
- **Evento de auditoria necessário:** Sim (criação, falha e download).
- **Dados sensíveis envolvidos:** Sim (dados comerciais e dados pessoais indiretos).

Checklist:

- [x] Não expõe dados sensíveis em logs
- [x] Verifica dono do recurso
- [x] Trata token expirado/ausente
- [x] Regras de CORS/headers aplicáveis revisadas

## 11. Estratégia de testes

| ID TC | Cenário | Tipo (Unit/Int/E2E) | Entrada | Esperado |
|---|---|---|---|---|
| TC-101 | Solicitar exportação válida | Integração | Filtros válidos | `202` + `job_id` |
| TC-102 | Solicitar exportação com data inválida | Integração | `start_date > end_date` | `400` |
| TC-103 | Consultar job de outro usuário | Integração | `job_id` de terceiro | `403` |
| TC-104 | Download de job concluído | E2E | job `completed` | `200` + arquivo CSV |
| TC-105 | Download de job expirado | Integração | `expires_at` passado | `410` |
| TC-106 | Limite excedido de exportações | Integração | 6ª requisição na hora | `429` |

### Matriz de rastreabilidade

| Requisito | Casos de teste |
|---|---|
| RF-101 | TC-101, TC-102 |
| RF-102 | TC-101, TC-104 |
| RF-103 | TC-103, TC-104 |
| RF-104 | TC-105 |
| RNF-101 | TC-104 + medição P95 |
| RNF-103 | TC-103 |

## 12. Operação e rollout

- **Flags de feature:** Sim (`FEATURE_REPORT_EXPORT_CSV`)
- **Estratégia de rollout:** Gradual (10% -> 50% -> 100%)
- **Monitoramento pós-release (métricas):** tempo médio de geração, taxa de falha do job, tamanho médio do CSV
- **Alertas específicos:** fila `reports` acima de 100 jobs pendentes por 5 min
- **Plano de rollback:** desabilitar flag + cancelar jobs em fila + manter endpoint oculto

## 13. Dependências e riscos

| Tipo | Item | Impacto | Mitigação |
|---|---|---|---|
| Dependência | Worker Celery ativo | Sem worker, sem geração de arquivo | Healthcheck + alerta de fila |
| Risco | Exportações muito grandes | Degradação de performance | Limite de período e paginação interna |
| Risco | Vazamento por autorização falha | Incidente de segurança | Testes de permissão + revisão de código |

## 14. Plano de entrega

| Etapa | Responsável | Data alvo | Status |
|---|---|---|---|
| Refinamento | PO + Tech Lead | 2026-06-22 | Concluído |
| Implementação | Backend/Frontend | 2026-06-27 | Concluído |
| Testes | QA + Dev | 2026-06-29 | Em andamento |
| Release | DevOps | 2026-07-01 | Planejado |

## 15. Evidências anexadas

- PRs relacionados: `#142`, `#149`
- Diagramas: atualização em `03-arquitetura/02-diagramas.md`
- Prints/outputs de teste: pipeline CI (job `reports-export`)
- Links de observabilidade: dashboard Grafana `reports-export-overview`

## 16. Definição de pronto (DoD)

- [x] RF e RNF sem placeholders
- [x] Endpoints e contratos documentados
- [x] Segurança revisada
- [x] Casos de teste executáveis e rastreáveis
- [x] Operação/monitoramento atualizados
- [ ] Aprovação técnica registrada

---

## Observação final

Este exemplo serve como **padrão de qualidade**: se uma nova feature tiver nível de detalhe similar, o time reduz retrabalho, acelera onboarding e melhora previsibilidade de entrega.

## Faça agora (10 minutos)

1. Compare sua feature atual com este exemplo.
2. Liste 3 lacunas de documentação.
3. Corrija as lacunas no template (`09`) e no SDD oficial.

## Checklist de saída

- [ ] Feature atual comparada com benchmark
- [ ] Lacunas identificadas e corrigidas
- [ ] Nível de clareza equivalente ao exemplo
