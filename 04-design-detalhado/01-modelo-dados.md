# Modelo de Dados

## Entidades Principais

### User (estende AbstractUser do Django)

```python
class User(AbstractUser):
    email = EmailField(unique=True)
    # USERNAME_FIELD = 'email'
    role = CharField(
        choices=[('admin', 'Admin'), ('user', 'User')],
        default='user',
        max_length=20,
    )
    created_at = DateTimeField(auto_now_add=True)
    updated_at = DateTimeField(auto_now=True)
```

### [SuaEntidadePrincipal]

```python
class NomeDaEntidade(Model):
    name = CharField(max_length=255)
    description = TextField(blank=True)
    owner = ForeignKey(User, on_delete=CASCADE, related_name='entidades')
    is_active = BooleanField(default=True)
    created_at = DateTimeField(auto_now_add=True)
    updated_at = DateTimeField(auto_now=True)

    class Meta:
        ordering = ['-created_at']
        verbose_name = 'Entidade'
        verbose_name_plural = 'Entidades'
        indexes = [
            models.Index(fields=['owner', 'is_active']),
        ]

    def __str__(self):
        return self.name
```

## Diagrama ER

```
+--------------+         +------------------------+
|    User      |  1    N |  NomeDaEntidade        |
|--------------|---------|------------------------|
| id (PK)      |         | id (PK)                |
| email        |         | name                   |
| first_name   |         | description            |
| last_name    |         | owner_id (FK -> User)  |
| role         |         | is_active              |
| created_at   |         | created_at             |
| updated_at   |         | updated_at             |
+--------------+         +------------------------+
```

## Convenções

- Todas as tabelas têm `created_at` e `updated_at` automáticos
- Soft delete via `is_active = False` (nunca deletar registros)
- Índices em campos usados em filtros frequentes
- Migrações sempre revisadas antes de aplicar em produção
- UUIDs como PK alternativo para exposição externa (quando necessário)
