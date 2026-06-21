# 11) Guia de Ritual Semanal (SDD vivo, sem burocracia)

Este guia define um ritual enxuto para manter o SDD atualizado ao longo da semana, sem travar entrega.

## Quando usar este arquivo

Use no início de cada sprint para combinar cadência de documentação com o time.

## Objetivo

- Evitar documentação desatualizada
- Reduzir retrabalho e dúvidas no time
- Garantir rastreabilidade entre requisito, implementação e testes

## Regras do ritual

1. **Pouco e frequente**: atualizações curtas todos os dias.
2. **Documentar decisão, não narrativa**: foque no que muda tecnicamente.
3. **Sem placeholder** no fechamento da sprint.
4. **1 dono por feature** para manter consistência.

---

## Segunda-feira — Planejar e alinhar (30-45 min)

### Meta do dia
Definir o que será entregue e o que precisa mudar no SDD.

### Ações
- Revisar backlog da sprint
- Selecionar features da semana
- Atualizar contexto e objetivos se necessário

### Arquivos normalmente tocados
- `01-visao-geral/01-contexto.md`
- `01-visao-geral/02-objetivos.md`
- `02-requisitos/01-requisitos-funcionais.md`

### Entregável de segunda
- RF/RNF iniciais definidos para cada feature prioritária

---

## Terça-feira — Refinar solução técnica (45-60 min)

### Meta do dia
Fechar arquitetura e design implementável.

### Ações
- Descrever impacto arquitetural
- Revisar contratos de API
- Definir regras de negócio e permissões

### Arquivos normalmente tocados
- `03-arquitetura/01-visao-arquitetural.md`
- `03-arquitetura/02-diagramas.md`
- `04-design-detalhado/03-interfaces.md`
- `04-design-detalhado/04-fluxos.md`

### Entregável de terça
- Fluxo principal e fluxo de falha da feature documentados

---

## Quarta-feira — Implementar com rastreabilidade (30 min de checkpoint)

### Meta do dia
Garantir que código e documentação andam juntos.

### Ações
- Durante implementação, registrar mudanças de contrato/modelo
- Atualizar design de módulos e modelo de dados
- Validar se decisões técnicas continuam válidas

### Arquivos normalmente tocados
- `04-design-detalhado/01-modelo-dados.md`
- `04-design-detalhado/02-design-modulos.md`
- `08-anexos/exemplos.md`

### Entregável de quarta
- Mudanças técnicas refletidas no SDD no mesmo dia

---

## Quinta-feira — Testes e segurança (45 min)

### Meta do dia
Transformar requisitos em validação objetiva.

### Ações
- Atualizar casos de teste por requisito
- Revisar testes negativos de segurança
- Revisar risco operacional da feature

### Arquivos normalmente tocados
- `06-testes/02-casos-testes.md`
- `05-seguranca/01-autenticacao-autorizacao.md`
- `05-seguranca/02-controles-seguranca.md`

### Entregável de quinta
- Matriz RF/RNF -> TC atualizada

---

## Sexta-feira — Fechamento e release readiness (30-45 min)

### Meta do dia
Fechar semana com documentação pronta para handoff/release.

### Ações
- Revisar deploy/monitoramento/backup
- Rodar checklist de qualidade do manual
- Eliminar placeholders restantes

### Arquivos normalmente tocados
- `07-operacional/01-deploy.md`
- `07-operacional/02-monitoramento.md`
- `07-operacional/03-backup-recuperacao.md`
- `06-checklists-qualidade.md`

### Entregável de sexta
- SDD da semana pronto para revisão técnica e release

---

## Ritual rápido diário (10 min) — formato stand-up técnico de documentação

Use estas 3 perguntas no daily:

1. O que mudou no sistema ontem que precisa entrar no SDD?
2. Qual decisão técnica ainda não está documentada?
3. Qual risco (segurança/teste/operação) ainda está sem dono?

---

## Papéis e responsabilidades

| Papel | Responsabilidade no ritual |
|---|---|
| Tech Lead | garantir consistência técnica e remover bloqueios |
| Dev Backend | atualizar API, regras e dados |
| Dev Frontend | atualizar fluxos de UI e contratos consumidos |
| QA | garantir rastreabilidade requisito -> teste |
| DevOps | validar parte operacional e alertas |
| PO/PM | validar valor de negócio e escopo |

---

## Indicadores do ritual (mensal)

Acompanhe 4 indicadores simples:

- **Cobertura documental da sprint**: % de features com SDD completo
- **Rastreabilidade**: % de RF com TC associado
- **Tempo de atualização**: tempo médio entre mudança no código e atualização no SDD
- **Incidentes por lacuna documental**: quantidade de problemas causados por doc desatualizada

## Meta sugerida

- Cobertura documental >= 90%
- Rastreabilidade >= 95%
- Tempo de atualização <= 24h
- Incidentes por lacuna documental = 0

---

## Checklist de fim de semana (5 minutos)

- [ ] Nenhuma feature crítica ficou sem RF/RNF
- [ ] Nenhum endpoint novo ficou sem contrato documentado
- [ ] Casos de teste críticos mapeados
- [ ] Itens operacionais atualizados (deploy/monitoramento/backup)
- [ ] Sem placeholders pendentes no que foi entregue

Se todos os itens estiverem marcados, o SDD está acompanhando a realidade do produto.

## Faça agora (15 minutos)

1. Defina o dono da documentação por feature.
2. Planeje os checkpoints de segunda a sexta.
3. Escolha 2 indicadores para começar a medir nesta sprint.

## Checklist de saída

- [ ] Ritual combinado com o time
- [ ] Donos definidos por feature
- [ ] Indicadores e metas publicados
