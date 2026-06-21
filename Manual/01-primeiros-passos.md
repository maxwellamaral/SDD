# 01) Primeiros passos

## Quando usar este arquivo

Use no início de uma nova feature, sprint ou discovery técnico para montar contexto mínimo antes de escrever no SDD.

## 1. Entenda o papel do SDD

No seu boilerplate, o SDD cobre:

- visão do produto e objetivos
- requisitos funcionais e não funcionais
- arquitetura e design detalhado
- segurança, testes e operação

Ele é o **mapa técnico do sistema**.

## 2. Defina o “pacote mínimo de contexto” antes de chamar o Claude

Sempre envie ao Claude:

- problema de negócio em 3 a 5 linhas
- usuário alvo
- fluxo principal do sistema
- stack real (já definida no projeto)
- restrições (prazo, equipe, budget)

### Exemplo pronto de pacote mínimo (copiar e adaptar)

- **Problema:** time gasta 30 min para consolidar relatório de pedidos.
- **Usuário alvo:** analista operacional.
- **Fluxo principal:** solicitar exportação -> processar -> baixar arquivo.
- **Stack:** Django + DRF + Vue + PostgreSQL + Redis.
- **Restrições:** 2 devs, entrega em 2 semanas, sem novo serviço cloud.

## 3. Ordem recomendada para preencher o SDD

1. `01-visao-geral/`
2. `02-requisitos/`
3. `03-arquitetura/`
4. `04-design-detalhado/`
5. `05-seguranca/`
6. `06-testes/`
7. `07-operacional/`
8. `08-anexos/`

Essa sequência evita retrabalho (arquitetura nasce de requisitos, não o contrário).

## 4. Convenção prática de escrita

- Um tópico = uma ideia
- Prefira tabelas para requisitos e decisões
- Sempre adicione IDs (RF, RNF, ADR, TC)
- Use linguagem objetiva e verificável

## 5. Definição de pronto (DoD) da documentação

Um arquivo está pronto quando:

- responde “o quê”, “por quê” e “como validar”
- tem exemplos concretos
- não contém placeholders como `_preencha_`
- está coerente com os demais arquivos

## Faça agora (15 minutos)

1. Abra `09-template-feature.md`.
2. Preencha apenas: identificação, contexto, objetivos e escopo.
3. Use o pacote mínimo acima para pedir rascunho ao Claude.
4. Valide com 3 perguntas:
	- Está mensurável?
	- Está implementável?
	- Está testável?

Se as 3 respostas forem “sim”, você já tem uma base sólida para seguir.

## Checklist de saída

- [ ] Contexto mínimo definido
- [ ] Ordem de preenchimento clara
- [ ] Primeira versão pronta para ir ao `02-workflow-sdd-com-claude.md`
