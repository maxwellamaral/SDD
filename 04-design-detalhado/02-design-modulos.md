# Design dos Módulos e Classes

## App: users

### Estrutura

```
apps/users/
├── admin.py
├── apps.py
├── models.py
├── serializers.py
├── views.py
├── urls.py
├── permissions.py
├── services.py
└── tests/
    ├── test_models.py
    ├── test_views.py
    └── test_serializers.py
```

### Endpoints

| Método | Endpoint                   | Descrição                      | Auth |
|--------|----------------------------|--------------------------------|------|
| POST   | /api/v1/auth/register/     | Cadastro                       | Não  |
| POST   | /api/v1/auth/login/        | Login -> JWT                   | Não  |
| POST   | /api/v1/auth/refresh/      | Refresh do access token        | Não  |
| POST   | /api/v1/auth/logout/       | Invalida refresh token         | Sim  |
| GET    | /api/v1/users/me/          | Perfil do usuário autenticado  | Sim  |
| PATCH  | /api/v1/users/me/          | Atualiza perfil                | Sim  |

## App: [app_principal]

### Estrutura

```
apps/[app_principal]/
├── models.py
├── serializers.py
├── views.py       # ViewSet CRUD completo
├── urls.py
├── filters.py     # django-filter
├── services.py
├── tasks.py       # Celery (opcional)
└── tests/
```

### Endpoints

| Método | Endpoint                   | Descrição           | Auth |
|--------|----------------------------|---------------------|------|
| GET    | /api/v1/[recurso]/         | Listar (paginado)   | Sim  |
| POST   | /api/v1/[recurso]/         | Criar               | Sim  |
| GET    | /api/v1/[recurso]/{id}/    | Detalhe             | Sim  |
| PUT    | /api/v1/[recurso]/{id}/    | Atualizar completo  | Sim  |
| PATCH  | /api/v1/[recurso]/{id}/    | Atualizar parcial   | Sim  |
| DELETE | /api/v1/[recurso]/{id}/    | Deletar (soft)      | Sim  |

## Padrão de ViewSet

```python
class EntidadeViewSet(viewsets.ModelViewSet):
    serializer_class = EntidadeSerializer
    permission_classes = [IsAuthenticated]
    filter_backends = [DjangoFilterBackend, SearchFilter, OrderingFilter]
    filterset_fields = ['is_active']
    search_fields = ['name', 'description']
    ordering_fields = ['created_at', 'name']

    def get_queryset(self):
        return NomeDaEntidade.objects.filter(owner=self.request.user)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
```
