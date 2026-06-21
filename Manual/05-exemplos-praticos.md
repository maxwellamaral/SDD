# 05) Exemplos práticos e intuitivos

## Quando usar este arquivo

Use quando a equipe estiver com descrições vagas e precisar transformar ideias em artefatos técnicos concretos.

## Exemplo A — Transformar ideia vaga em requisito útil

### Vago
"Sistema deve ser rápido"

### Útil
- RNF-001: API deve responder em P95 < 300ms
- RNF-002: LCP do frontend < 2.5s
- RNF-003: throughput mínimo de 100 req/s

## Exemplo B — Requisito funcional que vira teste

### Requisito
RF-002: autenticar usuário via JWT (access + refresh)

### Testes derivados
- TC-001: login válido retorna 200 e tokens
- TC-002: senha inválida retorna 401
- TC-004: refresh válido retorna novo access

## Exemplo C — Regra de negócio que vira autorização

### Regra
RN-001: apenas dono do recurso pode editar/deletar

### Implementação esperada
- backend: `permissions.py` e filtro por usuário no queryset
- testes: usuário B não consegue alterar item do usuário A

## Exemplo D — Fluxo de falha bem documentado

Se refresh token expirar:
1. interceptor recebe 401
2. tentativa de refresh falha
3. frontend limpa sessão
4. redireciona para `/login`

Benefício: comportamento previsível e testável.

## Exemplo E — Operação orientada a incidente

Cenário: banco indisponível em produção.

No SDD operacional, deve existir:
- passo a passo de restore
- RTO alvo (< 1h)
- validação pós-recuperação (`/api/v1/health/`)
- registro do incidente e melhoria de processo

## Faça agora (10 minutos)

1. Pegue 1 frase vaga da sprint (ex.: "tem que ser rápido").
2. Converta para 1 RNF numérico.
3. Derive 1 caso de teste.

## Checklist de saída

- [ ] Ideia vaga virou requisito objetivo
- [ ] Requisito virou teste validável
- [ ] Existe exemplo de falha além do fluxo feliz
