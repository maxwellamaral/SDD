# Requisitos Funcionais

> Use o formato: **RF-NNN** | Descrição | Prioridade (Must/Should/Could/Won't)

## Módulo: Autenticação e Usuários

| ID     | Descrição                                                          | Prioridade |
|--------|--------------------------------------------------------------------|------------|
| RF-001 | O sistema deve permitir cadastro de usuários com e-mail e senha    | Must       |
| RF-002 | O sistema deve autenticar usuários via JWT (access + refresh token)| Must       |
| RF-003 | O sistema deve suportar recuperação de senha via e-mail            | Should     |
| RF-004 | O sistema deve permitir perfis de acesso (roles/permissões)        | Must       |

## Módulo: _[Substitua pelo módulo principal do seu projeto]_

| ID     | Descrição         | Prioridade |
|--------|-------------------|------------|
| RF-010 | _Requisito 1_     | Must       |
| RF-011 | _Requisito 2_     | Should     |
| RF-012 | _Requisito 3_     | Could      |

## Regras de Negócio

| ID     | Regra                                                             |
|--------|-------------------------------------------------------------------|
| RN-001 | _Ex: Um usuário só pode ter uma sessão ativa por vez_             |
| RN-002 | _Ex: Pedidos cancelados não podem ser reativados_                 |

## Casos de Uso Principais

- **UC-01:** Login de usuário
  - Ator: Usuário não autenticado
  - Fluxo principal: Acessa /login → informa credenciais → recebe tokens JWT → dashboard
  - Fluxo alternativo: Credenciais inválidas → exibe mensagem de erro

- **UC-02:** _[adicione seus casos de uso]_
