# SDD — Software Design Document

## Objetivo do Documento

Este SDD descreve a arquitetura, requisitos e decisões de design do projeto.
Serve como fonte de verdade para o time de desenvolvimento durante todo o ciclo de vida do software.

## O que é a metodologia SDD

**SDD (Software Design Document)** é uma abordagem de documentação técnica que organiza, de forma estruturada, as decisões de design de um sistema antes e durante a implementação.

Na prática, a metodologia SDD transforma conhecimento tácito do time em conhecimento explícito, cobrindo:

- contexto e objetivos
- requisitos funcionais e não funcionais
- arquitetura e design detalhado
- segurança, testes e operação

Ou seja: o SDD não é apenas "documento"; é um método para reduzir ambiguidade e alinhar produto, engenharia e operação.

## Breve histórico

A ideia de documentação de design de software vem da engenharia de software clássica (décadas de 1970 e 1980), quando projetos maiores exigiram mais previsibilidade e governança.

Com o tempo, a prática evoluiu:

- **modelo tradicional (waterfall):** documentos longos e estáticos, feitos no início do projeto;
- **modelo moderno (ágil/devops):** documentação viva, incremental, revisada junto com o código.

O SDD moderno combina o melhor dos dois mundos: estrutura suficiente para dar clareza, com atualização contínua para acompanhar mudanças reais do produto.

## Para que serve

A metodologia SDD serve para:

- alinhar stakeholders sobre o que será construído e por quê
- registrar decisões técnicas e seus trade-offs
- facilitar onboarding de novos desenvolvedores
- melhorar rastreabilidade (requisito -> design -> teste -> operação)
- reduzir retrabalho, decisões conflitantes e riscos de produção

## Vantagens da metodologia SDD

- **Clareza técnica:** reduz interpretações diferentes do mesmo requisito.
- **Melhor comunicação:** integra produto, engenharia, QA e DevOps no mesmo artefato.
- **Rastreabilidade:** facilita auditoria e evolução segura do sistema.
- **Onboarding mais rápido:** novos membros entendem contexto e decisões com menos dependência de conversas informais.
- **Mais previsibilidade:** decisões explícitas ajudam em estimativas e planejamento.

## Desvantagens e cuidados

- **Custo de manutenção:** se não houver disciplina, o documento desatualiza rápido.
- **Risco de burocracia:** excesso de detalhe pode atrasar execução.
- **Falsa sensação de segurança:** documento bom no papel não substitui validação em código e testes.
- **Sobrecarga inicial:** times sem hábito podem sentir aumento de trabalho no começo.

### Como evitar os pontos negativos

- manter o SDD **curto, incremental e versionado**
- atualizar junto com a feature (não só no fim)
- usar checklists e critérios de pronto
- priorizar seções com maior risco (segurança, testes, operação)

## Quando **não** usar SDD completo

Nem toda mudança precisa preencher todas as seções do SDD. Use esforço proporcional.

### Casos em que o SDD completo pode ser excessivo

- **Correção pontual de bug** sem impacto arquitetural
- **Refatoração interna** sem mudança de comportamento externo
- **Ajuste visual pequeno** (UI copy, espaçamento, cor)
- **Spike técnico curto** para aprendizado/validação rápida

### O que usar nesses casos (alternativa leve)

Em vez de SDD completo, registre um **mini-design** com 5 itens:

1. contexto (1-2 linhas)
2. mudança proposta
3. risco principal
4. validação (teste/critério)
5. impacto operacional (se houver)

### Regra prática de decisão

Use **SDD completo** se a mudança tiver pelo menos 1 dos pontos abaixo:

- novo fluxo de negócio
- novo endpoint/contrato
- impacto em segurança/autorização
- impacto em dados/migração
- impacto operacional (deploy, monitoramento, rollback)

Se não tiver nenhum desses pontos, o **mini-design** geralmente é suficiente.

## Como usar os arquivos SDD para gerar código com Claude

Sim, você pode usar os arquivos Markdown do SDD como base para geração de código com Claude — e esse é um dos usos mais eficientes da metodologia.

A lógica é simples: o SDD vira um **contrato técnico** para a IA. Quanto melhor estiverem requisitos, interfaces, regras e testes, melhor será o código gerado.

### Fluxo recomendado

1. Selecione **uma feature por vez** (não o sistema inteiro).
2. Reúna os arquivos relevantes do SDD:
	- `02-requisitos/` (RF/RNF)
	- `04-design-detalhado/03-interfaces.md` (contratos de API)
	- `04-design-detalhado/04-fluxos.md` (regras e comportamento)
	- `05-seguranca/` (autorização e controles)
	- `06-testes/02-casos-testes.md` (TCs)
3. Envie ao Claude somente o contexto necessário da feature.
4. Gere código por camada (backend -> frontend -> testes).
5. Faça refino final com base em checklist e rastreabilidade.

### Regra de ouro para geração de código

- peça mudanças **por arquivo**
- peça sempre **rastreabilidade** (RF/RNF -> código -> testes)
- não aceite saída sem cenário de erro e sem segurança

### Dia 1 (30 minutos) — execução rápida

Se você está começando agora, rode este plano enxuto:

1. **(0-5 min) Escolha 1 feature**
	- Defina nome da feature, objetivo e risco principal.

2. **(5-10 min) Reúna contexto mínimo do SDD**
	- RF/RNF relevantes em `02-requisitos/`
	- contrato em `04-design-detalhado/03-interfaces.md`
	- regra de segurança em `05-seguranca/`

3. **(10-18 min) Execute prompt de backend (Etapa 1)**
	- Peça alterações por arquivo e validações de erro/permissão.

4. **(18-24 min) Execute prompt de frontend (Etapa 2)**
	- Peça fluxo mínimo com loading/erro/sucesso.

5. **(24-30 min) Execute prompt de testes (Etapa 3)**
	- Gere ao menos 1 teste de sucesso e 1 de falha.

#### Entregável esperado ao final dos 30 minutos

- 1 feature definida
- 1 rascunho backend
- 1 rascunho frontend
- 2 testes mínimos (sucesso + falha)
- rastreabilidade inicial RF/RNF -> código -> teste

## Roteiro completo de prompts por etapa (copiar/colar no Claude)

> Substitua os campos entre colchetes antes de enviar.

### Etapa 1 — Backend (Django + DRF)

Prompt:

"Atue como engenheiro backend sênior em Django 5 + DRF.

Objetivo: implementar a feature [NOME_DA_FEATURE] com base no SDD.

Contexto SDD:
- RF relevantes: [RF-XXX, RF-YYY]
- RNF relevantes: [RNF-XXX, RNF-YYY]
- Regras de negócio: [RN-XXX, RN-YYY]
- Contratos de API: [cole endpoints, request/response]
- Regras de segurança: [autorização, throttling, validações]

Restrições:
- stack fixa: Django + DRF + PostgreSQL + Redis
- não introduzir novas bibliotecas sem justificar
- manter padrão de arquitetura existente

Tarefa:
1) gerar alterações por arquivo (models, serializers, views/viewsets, urls, permissions, services)
2) incluir tratamento de erros e validações
3) incluir comentários curtos apenas onde necessário
4) mapear cada alteração para RF/RNF

Formato de saída:
- Arquivo: [caminho]
- Objetivo da alteração
- Código proposto
- Requisito atendido (RF/RNF)
"

### Etapa 2 — Frontend (Vue 3)

Prompt:

"Atue como engenheiro frontend sênior em Vue 3 (Composition API).

Objetivo: implementar a interface da feature [NOME_DA_FEATURE] consumindo a API já definida no SDD.

Contexto SDD:
- Fluxo funcional: [resumo do fluxo]
- Contratos de API: [endpoints e payloads]
- Regras de erro: [401, 403, 422, 500 etc]
- Regras de segurança UX: [sessão expirada, permissões]

Tarefa:
1) gerar alterações por arquivo (services/api, stores, views/components, router se necessário)
2) implementar estados de loading/sucesso/erro
3) tratar cenários de falha e sessão expirada
4) manter consistência com padrões existentes

Formato de saída:
- Arquivo: [caminho]
- Objetivo da alteração
- Código proposto
- Requisito atendido (RF/RNF)
"

### Etapa 3 — Testes (backend + frontend)

Prompt:

"Atue como engenheiro de QA automation.

Objetivo: gerar testes para a feature [NOME_DA_FEATURE] com rastreabilidade total ao SDD.

Contexto SDD:
- Casos de teste esperados: [TC-XXX...]
- RF/RNF críticos: [lista]
- Regras de segurança: [lista]

Tarefa:
1) propor suíte mínima de testes backend (unitário + integração)
2) propor suíte mínima de testes frontend (componente + fluxo)
3) incluir testes negativos (permissão, validação, erro de API)
4) mapear cada teste para TC e RF/RNF

Formato de saída:
- Arquivo de teste: [caminho]
- Cenário validado
- Código de teste
- Rastreabilidade: TC -> RF/RNF
"

### Etapa 4 — Refino técnico final

Prompt:

"Atue como revisor técnico final.

Objetivo: revisar a implementação da feature [NOME_DA_FEATURE] e apontar gaps antes do merge.

Entradas:
- código gerado nas etapas backend/frontend/testes
- requisitos RF/RNF
- checklist de qualidade do SDD

Tarefa:
1) identificar inconsistências entre SDD e código
2) apontar riscos de segurança/performance/operação
3) sugerir ajustes mínimos por prioridade (alta, média, baixa)
4) devolver checklist final de pronto

Formato de saída:
- Gap encontrado
- Evidência (arquivo/trecho)
- Impacto
- Correção proposta
- Prioridade
"

### Etapa 5 — Prompt de consolidação (opcional)

Prompt:

"Com base em tudo que foi implementado para [NOME_DA_FEATURE], gere um resumo final com:
1) requisitos atendidos
2) arquivos alterados
3) testes criados
4) riscos remanescentes
5) decisão: pronto para merge? (sim/não + justificativa)

Use linguagem objetiva e inclua rastreabilidade RF/RNF -> código -> teste."

## Stack Tecnológica

| Camada     | Tecnologia         |
|------------|--------------------|
| Backend    | Python 3.12 / Django 5.x |
| API        | Django REST Framework |
| Frontend   | Vue.js 3 (Composition API) |
| Banco      | PostgreSQL 16      |
| Cache      | Redis              |
| Containers | Docker / Docker Compose |

## Escopo do Sistema

> **Preencha aqui:** descreva brevemente o que o sistema faz e o que está fora do escopo.

## Stakeholders

| Papel         | Responsabilidade              |
|---------------|-------------------------------|
| Product Owner | Definição de requisitos       |
| Tech Lead     | Decisões de arquitetura       |
| Dev Backend   | APIs Django / modelos         |
| Dev Frontend  | Interface Vue.js              |
| DevOps        | Infra, CI/CD, monitoramento   |

## Como Navegar no SDD

```
SDD/
├── 01-visao-geral/     → contexto e objetivos do projeto
├── 02-requisitos/      → funcionais, não-funcionais, regras de negócio
├── 03-arquitetura/     → visão arquitetural, diagramas, tecnologias
├── 04-design-detalhado/→ modelos de dados, módulos, interfaces, fluxos
├── 05-seguranca/       → autenticação, autorização, proteção de dados
├── 06-testes/          → estratégia, tipos de teste, critérios de aceite
├── 07-operacional/     → deploy, monitoramento, backup, observabilidade
└── 08-anexos/          → glossário, exemplos, referências
```

> **Dica:** mantenha os arquivos curtos, objetivos e bem referenciados entre si.
