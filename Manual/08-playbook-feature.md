# 08) Playbook de Feature — da ideia ao deploy

Este playbook é um roteiro operacional para tirar uma feature do papel sem perder rastreabilidade no SDD.

## Quando usar

Use este arquivo toda vez que uma nova feature entrar na sprint.

## Faça agora (20 minutos)

1. Preencha a Etapa 0.
2. Execute Etapas 1 e 2.
3. Valide critérios de saída dessas duas etapas.
4. Só então avance para arquitetura e design.

---

## Etapa 0 — Brief da feature (15 a 30 min)

Preencha:

- Nome da feature
- Problema que resolve
- Usuário impactado
- Métrica de sucesso
- Riscos principais

### Template rápido

- **Feature:** [nome]
- **Problema:** [dor atual]
- **Usuário:** [quem usa]
- **Métrica alvo:** [ex.: reduzir tempo de X em 30%]
- **Risco:** [ex.: concorrência de dados, latência, fraude]

---

## Etapa 1 — Atualizar visão e objetivos

Arquivos:

- `01-visao-geral/01-contexto.md`
- `01-visao-geral/02-objetivos.md`

O que atualizar:

- contexto da dor e impacto
- objetivo de negócio mensurável
- objetivo técnico mínimo

Critério de saída:

- há pelo menos 1 métrica de sucesso para a feature

---

## Etapa 2 — Definir requisitos rastreáveis

Arquivos:

- `02-requisitos/01-requisitos-funcionais.md`
- `02-requisitos/02-requisitos-nao-funcionais.md`

O que atualizar:

- RF-XXX da feature
- RNF com números (latência, disponibilidade, segurança)
- regras de negócio (RN-XXX)

Critério de saída:

- cada RF importante tem um teste candidato (TC)

---

## Etapa 3 — Desenhar solução técnica

Arquivos:

- `03-arquitetura/01-visao-arquitetural.md`
- `03-arquitetura/02-diagramas.md`
- `03-arquitetura/03-tecnologias.md`

O que atualizar:

- impacto arquitetural (se houver)
- fluxo de sequência da feature
- decisão técnica e justificativa (ADR quando necessário)

Critério de saída:

- fluxo principal e fluxo de falha estão documentados

---

## Etapa 4 — Detalhar design implementável

Arquivos:

- `04-design-detalhado/01-modelo-dados.md`
- `04-design-detalhado/02-design-modulos.md`
- `04-design-detalhado/03-interfaces.md`
- `04-design-detalhado/04-fluxos.md`

O que atualizar:

- modelo de dados (campos, índices, relacionamento)
- endpoint/contrato JSON
- regras de permissão
- fluxo completo de CRUD/ações

Critério de saída:

- outro dev consegue implementar só lendo essa seção

---

## Etapa 5 — Segurança por padrão

Arquivos:

- `05-seguranca/01-autenticacao-autorizacao.md`
- `05-seguranca/02-controles-seguranca.md`

O que atualizar:

- quem pode fazer o quê
- validações de input
- risco de abuso e mitigação (throttling, auditoria)

Critério de saída:

- existe ao menos 1 caso de teste negativo de segurança

---

## Etapa 6 — Estratégia de testes da feature

Arquivos:

- `06-testes/01-estrategia-testes.md`
- `06-testes/02-casos-testes.md`

O que atualizar:

- testes unitários (regra)
- integração (endpoint)
- E2E (fluxo do usuário)

Critério de saída:

- matriz mínima: RF/RNF -> TC -> tipo de teste

---

## Etapa 7 — Operação e release

Arquivos:

- `07-operacional/01-deploy.md`
- `07-operacional/02-monitoramento.md`
- `07-operacional/03-backup-recuperacao.md`

O que atualizar:

- impacto em deploy/config
- métricas e alertas da feature
- recuperação em caso de incidente

Critério de saída:

- runbook da feature existe e é executável

---

## Etapa 8 — Encerramento com evidências

Arquivos:

- `08-anexos/exemplos.md`
- `08-anexos/glossario.md`

O que atualizar:

- comandos usados
- exemplos da API/fluxo final
- termos novos do domínio

Critério de saída:

- documentação reproduzível por qualquer pessoa do time

---

## Prompt pronto (Claude) para tocar a feature

"Atue como tech lead e documente a feature no SDD existente sem quebrar consistência entre requisitos, arquitetura, design, segurança, testes e operação.

Feature: [nome]
Problema: [descrição]
Usuário: [perfil]
Regras de negócio: [lista]
Restrições: [prazo/equipe/infra]

Tarefas:
1) propor RF e RNF rastreáveis
2) mapear impacto em arquitetura e design
3) gerar casos de teste (unitário, integração, E2E)
4) gerar checklist de segurança e operação para release

Regras:
- não inventar stack diferente da adotada
- devolver alterações por arquivo
- sinalizar inconsistências encontradas"

---

## Mini exemplo (feature realista)

### Feature
Exportar relatório de pedidos em CSV

### Atualizações mínimas no SDD

- RF: usuário autenticado pode exportar pedidos filtrados
- RNF: exportação de até 10k linhas em < 20s
- Arquitetura: fila assíncrona para geração do arquivo (Celery)
- Interfaces: `POST /api/v1/reports/orders/export/`
- Segurança: só dono da conta baixa o arquivo
- Testes: sucesso, payload inválido, sem permissão, timeout
- Operação: alerta para fila travada e latência de exportação

### Métrica de sucesso

- reduzir tempo de geração manual de relatório de 30 min para < 2 min

---

## Checklist final da feature

- [ ] Requisitos atualizados e testáveis
- [ ] Contrato de API documentado
- [ ] Regras de segurança revisadas
- [ ] Casos de teste cobrindo sucesso e falha
- [ ] Deploy/monitoramento atualizados
- [ ] Evidências em anexos

Se todos os itens acima estiverem `ok`, a feature está pronta para revisão técnica e release.

## Checklist de saída

- [ ] Etapas 0 a 8 percorridas
- [ ] Critérios de saída atendidos por etapa
- [ ] Feature pronta para revisão/release
