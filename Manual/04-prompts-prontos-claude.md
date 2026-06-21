# 04) Prompts prontos para usar com Claude

## Quando usar este arquivo

Use quando você já tiver contexto mínimo da feature e precisar gerar rascunho técnico com qualidade.

> Dica: substitua os campos entre `[]` antes de enviar.

## Prompt 1 — Contexto e objetivos

"Atue como arquiteto de software. Com base no contexto abaixo, preencha os arquivos `01-contexto.md` e `02-objetivos.md` de forma objetiva e mensurável.

Contexto do produto: [descreva]
Usuários principais: [descreva]
Problema atual: [descreva]
Metas de negócio: [descreva]
Restrições: [prazo/equipe/budget]

Regras de saída:
1) usar tabelas quando útil
2) propor métricas claras
3) não inventar tecnologia fora da stack Django + Vue + Postgres + Redis"

## Prompt 2 — Requisitos com priorização

"Gere requisitos funcionais no formato RF-NNN e priorização Must/Should/Could/Won't. Em seguida, gere RNF com metas numéricas para performance, disponibilidade e segurança.

Escopo: [escopo da feature]
Fluxos principais: [fluxos]
Riscos: [riscos]

No final, devolva uma matriz rastreável: requisito -> teste sugerido."

## Prompt 3 — Revisão de consistência do SDD

"Revise os documentos do SDD e encontre inconsistências entre requisitos, arquitetura, design, testes e operação.

Para cada inconsistência, devolva:
- Severidade (alta/média/baixa)
- Onde ocorre
- Por que é problema
- Sugestão de correção objetiva"

## Prompt 4 — Segurança prática

"Com base na arquitetura Django + DRF + JWT + Vue, proponha melhorias práticas para os arquivos de segurança (`05-seguranca`) com foco em:
- autenticação/autorização
- proteção de dados
- hardening de produção
- auditoria e monitoramento de eventos críticos"

## Prompt 5 — Casos de teste executáveis

"A partir dos RF e RNF fornecidos, gere casos de teste objetivos (TC-XXX), incluindo entrada, resultado esperado e tipo de teste (unitário, integração, E2E). Priorize fluxos críticos e segurança."

---

## Como usar os prompts sem ambiguidade

### 1) Exemplo de entrada preenchida (rápida)

- Escopo: exportar pedidos em CSV
- Fluxos principais: solicitar exportação, consultar status, baixar arquivo
- Riscos: acesso indevido, timeout, fila congestionada

### 2) O que você deve esperar na resposta

- Requisitos com IDs (`RF-xxx`, `RNF-xxx`)
- Números concretos (ex.: P95, uptime, limite por hora)
- Mapeamento para testes (`TC-xxx`)
- Indicação de arquivos impactados

### 3) Critério de aceitação da resposta da IA

- [ ] Tem métrica numérica
- [ ] Tem regra de autorização
- [ ] Tem cenário de falha
- [ ] Não inventa tecnologia fora da stack

Se qualquer item falhar, refine o prompt com mais contexto antes de copiar para o SDD.

## Faça agora (10 minutos)

1. Escolha o Prompt 2 (requisitos) para uma feature real.
2. Preencha escopo, fluxos e riscos.
3. Execute e valide pelos critérios de aceitação.
4. Copie apenas o que for mensurável/testável para o SDD.

## Checklist de saída

- [ ] Prompt executado com contexto preenchido
- [ ] Resposta contém RF/RNF/TC com IDs
- [ ] Resposta passou nos 4 critérios de aceitação