# Lista Telefônica API

API de contatos em Spring Boot, com login por JWT. Código em `demo/`.

## Code Review Rules

Escreva os comentários da revisão em português do Brasil.

### Segurança

- Toda rota de `/contato` exige usuário autenticado. Só `/aut` é pública.
- Nunca monte SQL concatenando texto que veio da requisição.
  Caminho seguro: método do Spring Data ou consulta com parâmetro.

### Dados

- Operação que grava vários registros precisa ser atômica: ou grava tudo, ou nada.
