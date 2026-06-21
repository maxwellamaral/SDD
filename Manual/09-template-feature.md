# 09) Template de Feature (copiar e preencher)

> Use este template no início de cada sprint para documentar uma feature de ponta a ponta no SDD.

## Quando usar este arquivo

Use como ponto de partida obrigatório para qualquer feature nova.

## Faça agora (15 minutos)

1. Preencha seções 1 a 6.
2. Defina ao menos 1 RF, 1 RNF e 1 risco.
3. Envie para revisão rápida do Tech Lead.

---

## 1. Identificação da feature

- **Nome da feature:** 
- **Código/Tag (opcional):** 
- **Responsável técnico:** 
- **PM/PO responsável:** 
- **Data de criação:** 
- **Status:** Backlog | Refinamento | Em desenvolvimento | Em validação | Pronta para release

## 2. Contexto de negócio

- **Problema atual (As-Is):** 
- **Solução proposta (To-Be):** 
- **Usuários impactados:** 
- **Valor esperado para o negócio:** 

## 3. Objetivos mensuráveis

| Objetivo | Métrica atual | Meta | Prazo |
|---|---:|---:|---|
| O1 |  |  |  |
| O2 |  |  |  |

## 4. Escopo

### Dentro do escopo
- 
- 

### Fora do escopo
- 
- 

## 5. Requisitos funcionais (RF)

| ID | Descrição | Prioridade (Must/Should/Could/Won't) | Critério de aceite |
|---|---|---|---|
| RF- |  |  |  |
| RF- |  |  |  |

## 6. Requisitos não funcionais (RNF)

| ID | Categoria | Requisito | Meta |
|---|---|---|---|
| RNF- | Performance |  |  |
| RNF- | Disponibilidade |  |  |
| RNF- | Segurança |  |  |

## 7. Regras de negócio (RN)

| ID | Regra | Onde implementar |
|---|---|---|
| RN- |  | `serializers.py` / `services.py` / `permissions.py` |
| RN- |  |  |

## 8. Impacto arquitetural

- **Módulos afetados:**
- **Novo componente?** Sim/Não
- **Mudança em banco?** Sim/Não
- **Dependência externa?** Sim/Não
- **ADR necessária?** Sim/Não

### Decisão técnica (resumo)

- **Decisão:**
- **Alternativas consideradas:**
- **Justificativa:**

## 9. Design detalhado

### 9.1 Modelo de dados

- Entidades alteradas/criadas:
- Campos novos:
- Índices necessários:
- Migração:

### 9.2 Contratos de API

| Método | Endpoint | Request | Response sucesso | Response erro |
|---|---|---|---|---|
|  |  |  |  |  |

### 9.3 Fluxo principal

1. 
2. 
3. 

### 9.4 Fluxos alternativos/falha

- Falha A:
- Falha B:

## 10. Segurança e conformidade

- **Autorização (quem pode fazer o quê):**
- **Validação de entrada:**
- **Rate limit necessário:** Sim/Não
- **Evento de auditoria necessário:** Sim/Não
- **Dados sensíveis envolvidos:** Sim/Não

Checklist:

- [ ] Não expõe dados sensíveis em logs
- [ ] Verifica dono do recurso
- [ ] Trata token expirado/ausente
- [ ] Regras de CORS/headers aplicáveis revisadas

## 11. Estratégia de testes

| ID TC | Cenário | Tipo (Unit/Int/E2E) | Entrada | Esperado |
|---|---|---|---|---|
| TC- |  |  |  |  |
| TC- |  |  |  |  |

### Matriz de rastreabilidade

| Requisito | Casos de teste |
|---|---|
| RF- | TC- |
| RNF- | TC- |

## 12. Operação e rollout

- **Flags de feature:** Sim/Não
- **Estratégia de rollout:** Big-bang | Gradual | Canary
- **Monitoramento pós-release (métricas):**
- **Alertas específicos:**
- **Plano de rollback:**

## 13. Dependências e riscos

| Tipo | Item | Impacto | Mitigação |
|---|---|---|---|
| Dependência |  |  |  |
| Risco |  |  |  |

## 14. Plano de entrega

| Etapa | Responsável | Data alvo | Status |
|---|---|---|---|
| Refinamento |  |  |  |
| Implementação |  |  |  |
| Testes |  |  |  |
| Release |  |  |  |

## 15. Evidências anexadas

- PRs relacionados:
- Diagramas:
- Prints/outputs de teste:
- Links de observabilidade:

## 16. Definição de pronto (DoD)

- [ ] RF e RNF sem placeholders
- [ ] Endpoints e contratos documentados
- [ ] Segurança revisada
- [ ] Casos de teste executáveis e rastreáveis
- [ ] Operação/monitoramento atualizados
- [ ] Aprovação técnica registrada

---

## Prompt auxiliar para Claude (opcional)

"Preencha o template de feature abaixo mantendo consistência com o SDD atual e sem inventar tecnologia fora da stack definida.

Template: [cole este arquivo]
Contexto da feature: [descreva]
Restrições: [prazo/equipe/infra]

Regras:
1) saída objetiva, sem texto genérico
2) propor metas numéricas para RNF
3) mapear RF/RNF para TC
4) destacar lacunas de informação"