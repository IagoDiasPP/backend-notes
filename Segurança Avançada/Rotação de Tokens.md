# Rotação de Tokens

**Objetivo:** Entender o conceito de rotação de tokens e como ela aumenta a segurança no uso de Refresh Tokens.

---

# O que é Rotação de Tokens?

Rotação de tokens é a prática de gerar um novo Refresh Token sempre que um antigo é utilizado.

Fluxo:

```text
Refresh Token usado

↓

Novo Access Token

+

Novo Refresh Token
```

O token antigo deixa de ser válido.

---

# Por que utilizar?

Se um Refresh Token for roubado, ele pode ser usado para gerar novos Access Tokens.

Com rotação:

```text
Token usado uma vez

↓

Token antigo invalidado
```

Isso reduz o risco de reutilização.

---

# Fluxo tradicional

Sem rotação:

```text
Login

↓

Refresh Token fixo

↓

Renova vários Access Tokens
```

Problema:

Se o token vazar, continua válido.

---

# Fluxo com rotação

Com rotação:

```text
Login

↓

Refresh Token A

↓

Usa token

↓

Gera Refresh Token B

↓

Token A inválido
```

---

# Detecção de roubo

A rotação permite identificar reutilização suspeita.

Exemplo:

```text
Refresh Token A já foi usado

↓

Tentativa de usar novamente

↓

Possível token roubado
```

---

# Armazenamento

Normalmente o servidor mantém controle dos Refresh Tokens.

Exemplo:

```text
Usuário

↓

Refresh Token atual

↓

Banco de dados
```

---

# Relação com JWT

JWT normalmente é usado para Access Token.

O Refresh Token pode ser:

```text
JWT

ou

Token aleatório salvo no banco
```

Em muitos sistemas, utiliza-se token aleatório para maior controle.

---

# Quando utilizar?

Recomendado para:

- Aplicações com login persistente.
- Sistemas com alta segurança.
- Aplicações financeiras.
- APIs com usuários importantes.

---

# Erros comuns

- Reutilizar sempre o mesmo Refresh Token.
- Não invalidar tokens antigos.
- Não registrar uso dos tokens.
- Não possuir mecanismo de revogação.

---

# Boas práticas

- Gerar novo Refresh Token a cada renovação.
- Invalidar o token anterior.
- Armazenar tokens com segurança.
- Monitorar reutilização suspeita.
- Usar expiração.

---

# Cola rápida

### Rotação de Tokens

Troca o Refresh Token após cada uso.

---

### Fluxo

```text
Refresh Token A

↓

Usado

↓

Refresh Token B criado

↓

Token A inválido
```

---

# Resumo

A rotação de tokens aumenta a segurança ao impedir que um Refresh Token roubado seja reutilizado indefinidamente.

Fluxo:

```text
Usuário

↓

Refresh Token

↓

Novo Access Token

↓

Novo Refresh Token
```

É uma prática recomendada em sistemas modernos de autenticação.
```