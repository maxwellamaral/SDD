# Manual de Utilização do SDD com Claude

Este manual transforma o boilerplate do projeto em um **processo prático de documentação orientada por IA**.

## Como usar este manual na prática (resumo rápido)

Se você quer o caminho mais direto, siga esta sequência:

1. Abra `09-template-feature.md` e preencha o básico da feature (nome, problema, objetivo, escopo).
2. Use `04-prompts-prontos-claude.md` para gerar a primeira versão dos blocos.
3. Atualize os arquivos oficiais do SDD usando `03-como-preencher-cada-pasta.md`.
4. Valide com `06-checklists-qualidade.md`.
5. Compare com `10-exemplo-feature-preenchida.md` para ver o nível esperado.

Se bater dúvida no meio do caminho, volte para `08-playbook-feature.md`.

## Padrão de leitura (vale para todo o manual)

Para facilitar uso no dia a dia, os arquivos do `Manual/` seguem o mesmo formato sempre que aplicável:

1. **Quando usar este arquivo** — em qual momento da sprint abrir esse conteúdo.
2. **Faça agora** — ação curta e imediata para sair do zero.
3. **Exemplo rápido** — referência concreta de preenchimento/execução.
4. **Checklist de saída** — critério objetivo para saber se você concluiu.

Se você estiver sem tempo, leia apenas **Faça agora** + **Checklist de saída**.

## Para quem é

- Desenvolvedores backend/frontend
- Tech leads
- Product owners com apoio técnico

## Resultado esperado

Ao final, você conseguirá:

1. Preencher o SDD com consistência técnica
2. Usar o Claude para acelerar escrita e revisão
3. Evitar documentação genérica ou desalinhada com código
4. Manter o SDD vivo durante o desenvolvimento

## Quando usar o Claude (e quando não usar)

### Use o Claude quando você precisa

- acelerar rascunhos de requisitos, fluxos e contratos
- revisar consistência entre arquivos (ex.: RF vs testes)
- transformar notas soltas em texto técnico estruturado
- identificar lacunas (segurança, operação, métricas)

### Não use o Claude como fonte única quando

- a decisão depende de regra interna não documentada
- há números críticos (SLA, custo, capacidade) sem validação do time
- você está prestes a fechar release sem revisão técnica humana

Em resumo: **Claude acelera; o time decide**.

## Passo a passo recomendado (com a estrutura atual)

### Passo 1 — Defina a feature (5-10 min)

Preencha `09-template-feature.md` com:

- problema atual
- objetivo mensurável
- escopo dentro/fora

### Passo 2 — Gere primeira versão com IA (15-25 min)

Use os prompts de `04-prompts-prontos-claude.md` para gerar:

- RF/RNF
- regras de negócio
- fluxos e contratos de API

### Passo 3 — Distribua no SDD oficial (20-40 min)

Leve o conteúdo para os arquivos finais:

- `01-visao-geral/`
- `02-requisitos/`
- `03-arquitetura/`
- `04-design-detalhado/`
- `05-seguranca/`
- `06-testes/`
- `07-operacional/`

### Passo 4 — Faça revisão de qualidade (10-20 min)

Passe no checklist de `06-checklists-qualidade.md` e confirme:

- sem placeholders
- requisitos testáveis
- rastreabilidade RF/RNF -> TC
- segurança e operação cobertas

### Passo 5 — Feche com referência (5 min)

Compare com `10-exemplo-feature-preenchida.md`.
Se estiver no mesmo nível de clareza, está no caminho certo.

## Exemplo prático (copiar e executar)

### Cenário

Feature: **Exportar pedidos em CSV**

### Como executar com este manual

1. Preencher `09-template-feature.md` com objetivo: reduzir tempo de relatório de 30 min para < 2 min.
2. Rodar prompt de requisitos em `04-prompts-prontos-claude.md`.
3. Registrar RF em `02-requisitos/01-requisitos-funcionais.md`.
4. Registrar RNF de performance em `02-requisitos/02-requisitos-nao-funcionais.md`.
5. Atualizar contrato em `04-design-detalhado/03-interfaces.md` com endpoint de exportação.
6. Criar casos em `06-testes/02-casos-testes.md` (sucesso, erro, permissão, expiração).
7. Atualizar `07-operacional/02-monitoramento.md` com alerta de fila de exportação.

Se quiser ver pronto, use `10-exemplo-feature-preenchida.md` como referência completa.

## Estrutura deste manual

1. `01-primeiros-passos.md` — setup rápido e regras de uso
2. `02-workflow-sdd-com-claude.md` — fluxo completo do dia a dia
3. `03-como-preencher-cada-pasta.md` — o que escrever em cada arquivo
4. `04-prompts-prontos-claude.md` — prompts prontos para copiar/colar
5. `05-exemplos-praticos.md` — exemplos reais e intuitivos
6. `06-checklists-qualidade.md` — critérios de qualidade por seção
7. `07-erros-comuns.md` — armadilhas frequentes e como evitar
8. `08-playbook-feature.md` — roteiro operacional da ideia ao deploy
9. `09-template-feature.md` — template preenchível para cada feature
10. `10-exemplo-feature-preenchida.md` — exemplo completo baseado no template
11. `11-guia-ritual-semanal.md` — rotina semanal para manter o SDD vivo

## Trilha sugerida por perfil

### Dev (backend/frontend)

`09` -> `04` -> `03` -> `06`

### Tech Lead

`08` -> `10` -> `06` -> `11`

### PO/PM com apoio técnico

`01` -> `02` -> `05` -> `09`

## Regra de ouro

> **Não use o Claude para “inventar contexto”.** Sempre forneça fatos do projeto (regras de negócio, stack, restrições, métricas, decisões).

Sem contexto, a IA responde bonito; com contexto, responde útil.

## Dica final

Se você só tiver 30 minutos hoje: preencha metade do `09-template-feature.md` e valide com o checklist do `06`. Isso já evita a maior parte das lacunas que viram retrabalho depois.
