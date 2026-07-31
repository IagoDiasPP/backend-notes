# Refresh Token

**Objetivo:** Entender o que é Refresh Token e como ele permite renovar o acesso de usuários sem exigir novo login.

---

# O que é Refresh Token?

Refresh Token é um token utilizado para obter um novo Access Token quando o atual expira.

A ideia:

```text
Access Token expira

↓

Refresh Token gera outro
```

---

# Por que existe?

Access Tokens possuem tempo de vida curto por segurança.

Exemplo:

```text
Access Token

↓

Expira em 15 minutos
```

Sem Refresh Token:

```text
Usuário precisa fazer login novamente
```

---

# Fluxo de autenticação

Login:

```text
Usuário

↓

Credenciais

↓

Servidor gera:

Access Token

+

Refresh Token
```

---

# Renovação do token

Quando o Access Token expira:

```text
Cliente envia Refresh Token

↓

Servidor valida

↓

Novo Access Token criado
```

---

# Access Token x Refresh Token

## Access Token

Usado nas requisições.

Características:

```text
Vida curta

Maior exposição
```

Exemplo:

```http
Authorization: Bearer access_token
```

---

## Refresh Token

Usado apenas para renovar acesso.

Características:

```text
Vida longa

Maior proteção necessária
```

---

# Exemplo prático

Fluxo:

```text
Login

↓

Access Token + Refresh Token

↓

Usuário usa API

↓

Access Token expira

↓

Refresh Token gera novo token
```

---

# Armazenamento

O Refresh Token deve ser protegido.

Exemplos:

```text
Banco de dados

Cookie seguro

Armazenamento protegido
```

Evitar:

```text
LocalStorage sem proteção
```

---

# Refresh Token em Spring Security

Um fluxo comum:

```text
AuthController

↓

Gera tokens

↓

Salva Refresh Token

↓

Retorna para cliente
```

Renovação:

```text
POST /refresh-token

↓

Valida Refresh Token

↓

Retorna novo Access Token
```

---

# Quando utilizar?

Utilize Refresh Token quando:

- O Access Token possui expiração curta.
- A aplicação precisa manter login.
- Existem usuários autenticados por longos períodos.

---

# Erros comuns

- Deixar Refresh Token sem expiração.
- Não invalidar tokens antigos.
- Armazenar de forma insegura.
- Usar o Refresh Token para acessar APIs diretamente.

---

# Boas práticas

- Usar expiração definida.
- Armazenar com segurança.
- Revogar tokens quando necessário.
- Usar HTTPS.
- Associar token ao usuário.

---

# Cola rápida

### Access Token

```text
Acessa recursos
```

---

### Refresh Token

```text
Gera novos Access Tokens
```

---

### Fluxo

```text
Login

↓

Access Token + Refresh Token

↓

Token expira

↓

Novo Access Token
```

---

# Resumo

Refresh Token permite renovar a autenticação sem exigir que o usuário informe novamente suas credenciais.

Fluxo:

```text
Access Token expira

↓

Refresh Token validado

↓

Novo Access Token gerado
```

É uma prática comum em sistemas que utilizam autenticação baseada em JWT.
```