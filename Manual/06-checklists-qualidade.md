# 06) Checklists de qualidade do SDD

## Quando usar este arquivo

Use antes de revisão técnica, antes do merge e antes de release para decidir se a documentação está pronta.

## Checklist global

- [ ] Não há placeholders (`_preencha_`, `_adicione_`)
- [ ] RF, RNF, RN, ADR e TC possuem IDs
- [ ] Cada requisito relevante possui critério de validação
- [ ] Segurança, testes e operação refletem a arquitetura atual
- [ ] Documento está rastreável de ponta a ponta

## Checklist de requisitos

- [ ] RF descrevem comportamento observável
- [ ] RNF têm metas numéricas
- [ ] Casos de uso cobrem fluxo principal e alternativos

## Checklist de arquitetura e design

- [ ] Diagramas coerentes com módulos e endpoints
- [ ] Contratos de API incluem sucesso e erro
- [ ] Decisões técnicas têm justificativa

## Checklist de segurança

- [ ] Política JWT definida (tempo de vida e rotação)
- [ ] Hardening de produção documentado
- [ ] Logs e auditoria de eventos críticos

## Checklist de testes e operação

- [ ] Casos de teste mapeiam RF/RNF críticos
- [ ] Cobertura mínima definida e acompanhada
- [ ] Deploy, monitoramento e backup possuem runbook

---

## Score rápido (0 a 100)

Use esta régua para decidir se o bloco do SDD está pronto para revisão:

- Checklist global: **30 pontos**
- Requisitos: **20 pontos**
- Arquitetura e design: **20 pontos**
- Segurança: **15 pontos**
- Testes e operação: **15 pontos**

### Como pontuar

- Atendeu totalmente: soma os pontos do item
- Atendeu parcialmente: soma metade
- Não atendeu: zero

### Corte recomendado

- **>= 85**: pronto para revisão técnica
- **70 a 84**: precisa ajustes antes de revisar
- **< 70**: incompleto (não avançar para release)

## Exemplo rápido de uso

- Global: 30
- Requisitos: 15
- Arquitetura/design: 20
- Segurança: 10
- Testes/operação: 15

**Total = 90** -> pronto para revisão técnica.

## Faça agora (10 minutos)

1. Escolha 1 bloco do SDD de uma feature ativa.
2. Marque os checklists.
3. Calcule o score.
4. Se < 85, corrija os itens com maior risco (segurança/testes) primeiro.

## Checklist de saída

- [ ] Score calculado
- [ ] Decisão objetiva tomada (pronto / ajustar / incompleto)
- [ ] Ações de correção registradas
