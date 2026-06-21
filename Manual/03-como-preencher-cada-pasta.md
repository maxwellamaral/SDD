# 03) Como preencher cada pasta do boilerplate

## Quando usar este arquivo

Use quando surgir a dúvida "em qual arquivo esta informação deve entrar".

## `01-visao-geral`

### `01-contexto.md`
Escreva dor atual, impacto e urgência.

### `02-objetivos.md`
Defina objetivos mensuráveis.
Exemplo: reduzir tempo de processamento de pedidos de 2h para 15min.

---

## `02-requisitos`

### `01-requisitos-funcionais.md`
Liste comportamentos esperados (RF-001, RF-002...).

### `02-requisitos-nao-funcionais.md`
Defina metas técnicas: P95, uptime, RTO, segurança, cobertura.

---

## `03-arquitetura`

### `01-visao-arquitetural.md`
Explique estilo arquitetural e fronteiras.

### `02-diagramas.md`
Inclua fluxos de sequência e implantação.

### `03-tecnologias.md`
Justifique escolhas (não só listar ferramentas).

---

## `04-design-detalhado`

### `01-modelo-dados.md`
Modelos, relacionamentos, índices e convenções.

### `02-design-modulos.md`
Apps/módulos, responsabilidades e endpoints.

### `03-interfaces.md`
Contratos JSON, padrões de erro e autenticação.

### `04-fluxos.md`
Fluxos críticos com regras de negócio por etapa.

---

## `05-seguranca`

Documente autenticação, autorização, throttling, CORS, checklist de hardening.

---

## `06-testes`

Estratégia (pirâmide) + casos de teste rastreáveis com RF/RNF.

---

## `07-operacional`

Deploy por ambiente, observabilidade, backup e restore.

---

## `08-anexos`

Comandos úteis, glossário e referências externas.

---

## Exemplo mínimo por pasta (para não travar)

### `01-visao-geral` (mínimo)

- Contexto: "relatórios manuais consomem 30 min por execução".
- Objetivo: "reduzir para < 2 min em 30 dias".

### `02-requisitos` (mínimo)

- RF-101: usuário autenticado solicita exportação CSV.
- RNF-101: exportação de 10k linhas em < 20s (P95).

### `03-arquitetura` (mínimo)

- Sequência: frontend solicita -> backend enfileira -> worker gera arquivo.
- Decisão: processamento assíncrono para evitar timeout.

### `04-design-detalhado` (mínimo)

- Endpoint: `POST /api/v1/reports/orders/export/`.
- Erro esperado: `403` para usuário sem permissão.

### `05-seguranca` (mínimo)

- Regra: somente dono pode baixar arquivo exportado.
- Mitigação: throttling de 5 exportações/hora.

### `06-testes` (mínimo)

- TC-101 sucesso da exportação.
- TC-102 acesso indevido retorna `403`.

### `07-operacional` (mínimo)

- Alerta: fila de exportação acima de 100 jobs por 5 min.
- Rollback: desabilitar feature flag.

### `08-anexos` (mínimo)

- 1 comando útil usado na feature.
- 1 termo novo no glossário.

## Faça agora (15 minutos)

1. Pegue uma feature em andamento.
2. Distribua 1 informação em cada pasta crítica (`02`, `04`, `06`, `07`).
3. Confirme que cada item ficou no arquivo correto.

## Checklist de saída

- [ ] Cada informação da feature está na pasta certa
- [ ] Há ao menos um exemplo mínimo preenchido
- [ ] Não existem decisões técnicas "órfãs" fora do SDD
