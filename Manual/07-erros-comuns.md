# 07) Erros comuns ao usar SDD com IA (e como evitar)

## Quando usar este arquivo

Use quando a documentação parecer "bonita, mas fraca" ou quando o time começar a divergir sobre o que foi decidido.

## 1) Pedir “gera tudo” em um único prompt

**Problema:** documento fica genérico e incoerente.

**Correção:** gerar por bloco (visão, requisitos, arquitetura...).

## 2) Aceitar texto sem validação técnica

**Problema:** decisões inconsistentes com stack real.

**Correção:** sempre revisar com checklist e comparação com o projeto.

## 3) Ignorar rastreabilidade

**Problema:** requisito não vira teste, e bug escapa.

**Correção:** mapear RF/RNF -> TC explicitamente.

## 4) Tratar segurança como apêndice

**Problema:** riscos aparecem só em produção.

**Correção:** preencher `05-seguranca` desde o início.

## 5) Não atualizar operação

**Problema:** time não sabe restaurar serviço em incidente.

**Correção:** manter `07-operacional` atualizado a cada release.

## 6) Deixar placeholders no documento final

**Problema:** falsa sensação de documentação pronta.

**Correção:** usar checklist global antes de fechar sprint.

---

## Sinais de alerta (detectar cedo)

Use estes sinais para identificar que você está caindo nos erros acima:

- **Texto bonito, mas genérico:** faltam IDs (RF/RNF/TC) e números.
- **Arquivos em conflito:** requisito fala A, teste valida B.
- **Sem cenários de falha:** só existe fluxo feliz documentado.
- **Segurança rasa:** não está claro "quem pode fazer o quê".
- **Operação esquecida:** nova feature sem alerta/rollback.
- **Placeholders restantes:** `_preencha_` ainda visível perto da entrega.

## Ação imediata quando aparecer alerta

1. Volte para `06-checklists-qualidade.md`.
2. Identifique o bloco com menor pontuação.
3. Corrija primeiro o que impacta segurança/testes.
4. Só depois refine linguagem e organização.

---

## Atalho mental para qualidade

Se uma seção do SDD não responde **“como implementar”** e **“como validar”**, ela ainda não está pronta.

## Faça agora (10 minutos)

1. Compare a feature atual com os 6 erros comuns.
2. Marque quais sinais de alerta apareceram.
3. Aplique a ação imediata em ordem de risco.

## Checklist de saída

- [ ] Sinais de alerta identificados
- [ ] Erro raiz priorizado
- [ ] Correção aplicada no SDD
