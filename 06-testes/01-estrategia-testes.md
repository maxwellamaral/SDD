# Estratégia de Testes

## Pirâmide de Testes

```
      /\
     /  \      E2E (Playwright) — poucos, lentos
    /----\
   /      \    Integração (APIClient DRF) — moderados
  /--------\
 /          \ Unitários (pytest / Vitest) — muitos, rápidos
/____________\
```

## Backend (Python/Django)

### Ferramentas

| Ferramenta   | Uso                          |
|--------------|------------------------------|
| pytest-django| Runner de testes             |
| factory-boy  | Factories / fixtures         |
| faker        | Dados falsos                 |
| coverage.py  | Cobertura de código          |

### Teste de API (integração)

```python
# tests/test_views.py
def test_criar_recurso(api_client, user):
    api_client.force_authenticate(user=user)
    response = api_client.post('/api/v1/recurso/', {'name': 'Teste'})
    assert response.status_code == 201
    assert response.data['name'] == 'Teste'
```

### Cobertura Mínima

```
Models:       90%
Serializers:  85%
Views:        80%
Services:     90%
Meta geral: >= 80%
```

```bash
pytest --cov=apps --cov-report=html
```

## Frontend (Vue.js)

### Ferramentas

| Ferramenta             | Uso                          |
|------------------------|------------------------------|
| Vitest                 | Runner de testes unitários   |
| @vue/test-utils        | Montar componentes Vue       |
| @testing-library/vue   | Testes orientados ao usuário |
| MSW                    | Mock de chamadas à API       |

### Teste de Componente

```javascript
import { mount } from '@vue/test-utils'
import LoginForm from '@/components/LoginForm.vue'

test('emite evento ao submeter formulário válido', async () => {
  const wrapper = mount(LoginForm)
  await wrapper.find('input[type=email]').setValue('user@test.com')
  await wrapper.find('input[type=password]').setValue('senha123')
  await wrapper.find('button[type=submit]').trigger('click')
  expect(wrapper.emitted('submit')).toBeTruthy()
})
```

### Teste de Store Pinia

```javascript
import { setActivePinia, createPinia } from 'pinia'
import { useAuthStore } from '@/stores/auth'

test('login atualiza isAuthenticated', async () => {
  setActivePinia(createPinia())
  const store = useAuthStore()
  await store.login('user@test.com', 'senha')
  expect(store.isAuthenticated).toBe(true)
})
```
