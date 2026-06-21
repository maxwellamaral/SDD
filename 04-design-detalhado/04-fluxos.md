# Fluxos e Regras de Negócio

## Fluxo de Autenticação

```
1. Usuário acessa rota protegida
2. Vue Router guard verifica authStore.isAuthenticated
3. Se nao autenticado -> redireciona para /login
4. Usuário insere email + senha
5. POST /api/v1/auth/login/
6. Backend valida credenciais, retorna {access, refresh}
7. Pinia salva tokens (localStorage via persistedstate)
8. Redirect para rota original
```

## Fluxo de Refresh de Token

```
1. Axios interceptor recebe 401
2. Chama POST /api/v1/auth/refresh/ com refreshToken
   a. Sucesso -> atualiza accessToken -> retry da request original
   b. Falha   -> logout() -> redirect para /login
```

## Fluxo de CRUD

```
[Listar]
1. Componente monta -> chama store action
2. GET /api/v1/recurso/?page=1
3. Backend filtra pelo usuário autenticado
4. Retorna lista paginada
5. Store atualiza state -> componente re-renderiza

[Criar]
1. Usuário preenche formulário -> submit
2. POST /api/v1/recurso/ com payload
3. Backend valida -> salva -> 201
4. Store adiciona item ao state
5. Toast de sucesso -> redireciona
```

## Regras de Negócio

> Documente aqui as regras específicas do seu domínio:

| ID     | Regra                                                          | Onde Implementar      |
|--------|----------------------------------------------------------------|-----------------------|
| RN-001 | Apenas o dono pode editar/deletar o recurso                    | permissions.py        |
| RN-002 | Campo X obrigatório quando Y = true                            | serializers.py        |
| RN-003 | Ao criar Z, enviar e-mail de notificação                       | services.py + Celery  |
| RN-004 | _Adicione suas regras aqui_                                    |                       |
