# Interfaces e Contratos

## Contratos da API REST

### Padrão de Response

**Sucesso (200/201):**
```json
{
  "id": 1,
  "name": "Exemplo",
  "created_at": "2024-01-01T00:00:00Z"
}
```

**Lista paginada (200):**
```json
{
  "count": 100,
  "next": "http://api/v1/recurso/?page=2",
  "previous": null,
  "results": [...]
}
```

**Erro de validação (400):**
```json
{
  "field_name": ["Mensagem de erro."],
  "non_field_errors": ["Erro geral."]
}
```

**Não autorizado (401):**
```json
{
  "detail": "Authentication credentials were not provided."
}
```

## Configuração Axios (Frontend)

```javascript
// src/services/api.js
import axios from 'axios'
import { useAuthStore } from '@/stores/auth'

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8000/api/v1',
  timeout: 10000,
})

api.interceptors.request.use(config => {
  const auth = useAuthStore()
  if (auth.accessToken) {
    config.headers.Authorization = `Bearer ${auth.accessToken}`
  }
  return config
})

api.interceptors.response.use(
  response => response,
  async error => {
    if (error.response?.status === 401) {
      // tenta refresh, senao redireciona para /login
    }
    return Promise.reject(error)
  }
)

export default api
```

## Interface Pinia Store (Auth)

```javascript
// src/stores/auth.js
export const useAuthStore = defineStore('auth', {
  state: () => ({
    accessToken: null,
    refreshToken: null,
    user: null,
  }),
  getters: {
    isAuthenticated: state => !!state.accessToken,
  },
  actions: {
    async login(email, password) { /* chama API, salva tokens */ },
    async logout() { /* invalida tokens, limpa state */ },
    async refreshTokens() { /* usa refreshToken para obter novo access */ },
  },
  persist: true,
})
```
