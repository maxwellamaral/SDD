# Casos de Teste

## Autenticação

| TC     | Cenário                             | Entrada                    | Esperado            |
|--------|-------------------------------------|----------------------------|---------------------|
| TC-001 | Login com credenciais válidas       | email + senha corretos     | 200, {access, refresh} |
| TC-002 | Login com senha errada              | email certo, senha errada  | 401                 |
| TC-003 | Login com usuário inexistente       | email inválido             | 401                 |
| TC-004 | Refresh com token válido            | refreshToken válido        | 200, novo accessToken |
| TC-005 | Refresh com token expirado          | refreshToken expirado      | 401                 |
| TC-006 | Acesso a rota protegida sem token   | sem header Authorization   | 401                 |

## [Módulo Principal]

| TC     | Cenário                             | Entrada                    | Esperado            |
|--------|-------------------------------------|----------------------------|---------------------|
| TC-010 | Criar recurso válido                | dados completos            | 201, objeto criado  |
| TC-011 | Criar recurso sem campo obrigatório | campo faltando             | 400, erro de validação |
| TC-012 | Listar recursos do usuário          | usuário autenticado        | 200, lista paginada |
| TC-013 | Listar recursos de outro usuário    | user diferente             | 200, lista vazia    |
| TC-014 | Atualizar recurso próprio           | dados válidos              | 200, objeto atualizado |
| TC-015 | Deletar recurso de outro usuário    | user B tenta deletar de A  | 404                 |

## Critérios de Aceitação

- [ ] Todos os endpoints têm pelo menos 1 teste de sucesso e 1 de falha
- [ ] Cobertura >= 80% no backend
- [ ] Testes de componentes para fluxos críticos (login, CRUD principal)
- [ ] Todos os testes passam no CI antes do merge
- [ ] Nenhum test com `skip` sem justificativa documentada
