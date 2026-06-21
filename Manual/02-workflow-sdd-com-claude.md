# 02) Workflow SDD com Claude (passo a passo)

## Quando usar este arquivo

Use após definir o contexto inicial da feature para conduzir a execução em etapas e evitar documentação solta.

## Etapa 1 — Coletar insumos

Antes de pedir texto para o Claude, levante:

- funcionalidades prioritárias
- restrições técnicas
- riscos de negócio
- métricas de sucesso

## Etapa 2 — Gerar primeira versão por bloco

Trabalhe arquivo por arquivo, não o SDD inteiro de uma vez.

Exemplo de ciclo:

1. preencher `01-contexto.md`
2. revisar com time
3. só então seguir para `02-objetivos.md`

## Etapa 3 — Pedir revisão crítica (não só reescrita)

Depois da primeira versão, peça ao Claude para:

- detectar inconsistências
- identificar lacunas de decisão
- apontar itens não testáveis
- sugerir critérios de aceite

## Etapa 4 — Converter texto em artefato executável

Sempre que possível, transforme descrição em:

- endpoint
- caso de teste
- regra de autorização
- métrica de monitoramento

## Etapa 5 — Governança contínua

A cada mudança relevante da feature:

- atualize requisitos
- atualize design
- atualize testes
- atualize operação (deploy/monitoramento)

## Ritmo recomendado

- Refinamento: atualizar `01`, `02`
- Planejamento técnico: atualizar `03`, `04`
- Implementação: atualizar `06`
- Release: atualizar `05`, `07`

## Exemplo ponta a ponta (rodada de 1 feature)

### Entrada

- Feature: exportar pedidos em CSV
- Objetivo: reduzir tempo de relatório de 30 min para < 2 min
- Risco: vazamento de dados entre usuários

### Saída esperada por etapa

1. **Etapa 1 (insumos):** problema, usuário, métrica e risco explícitos.
2. **Etapa 2 (rascunho):** RF/RNF iniciais com IDs.
3. **Etapa 3 (revisão crítica):** lista de inconsistências com severidade.
4. **Etapa 4 (executável):** endpoint + TCs + regra de permissão.
5. **Etapa 5 (governança):** atualização de segurança e operação.

## Checklist de execução rápida (antes de encerrar a rodada)

- [ ] Existe ao menos 1 RF e 1 RNF para a feature
- [ ] Existe ao menos 1 caso de teste negativo
- [ ] Existe decisão de autorização documentada
- [ ] Existe impacto operacional (mesmo que "sem impacto")

## Faça agora (20 minutos)

1. Escolha 1 feature da sprint.
2. Passe pelas etapas 1 e 2.
3. Gere no mínimo 1 RF, 1 RNF e 1 TC.
4. Registre o resultado no SDD oficial.

## Checklist de saída

- [ ] Workflow aplicado ponta a ponta em ao menos 1 rodada
- [ ] Entregáveis por etapa registrados
- [ ] Itens de segurança, teste e operação incluídos
