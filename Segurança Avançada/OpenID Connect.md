# OpenID Connect

**Objetivo:** Entender o que é OpenID Connect e como ele adiciona autenticação ao OAuth2.

---

# O que é OpenID Connect?

OpenID Connect (OIDC) é uma camada de autenticação construída sobre o OAuth2.

Enquanto OAuth2 responde:

```text
O que uma aplicação pode acessar?
```

O OpenID Connect responde:

```text
Quem é o usuário?
```

---

# OAuth2 x OpenID Connect

## OAuth2

Focado em autorização:

```text
Permitir acesso a recursos
```

---

## OpenID Connect

Focado em autenticação:

```text
Identificar o usuário
```

---

# Como funciona?

O usuário tenta acessar uma aplicação:

```text
Usuário

↓

Aplicação

↓

OpenID Provider

↓

Autenticação

↓

Tokens retornados
```

---

# OpenID Provider

É o servidor responsável pela autenticação.

Exemplos:

```text
Google

Keycloak

Auth0
```

Ele autentica o usuário e fornece informações de identidade.

---

# Tokens utilizados

O OIDC utiliza principalmente:

## Access Token

Usado para acessar APIs.

```text
Acesso ao recurso
```

---

## ID Token

Usado para identificar o usuário.

Contém informações como:

```text
Nome

Email

Identificador do usuário
```

Normalmente é um JWT.

---

# Fluxo com Spring Security

Exemplo:

```text
Usuário

↓

Login

↓

OpenID Provider

↓

ID Token + Access Token

↓

Spring Security autentica usuário
```

---

# Exemplo prático

Login com Google:

```text
Usuário clica:

"Entrar com Google"

↓

Google autentica

↓

Retorna identidade

↓

Aplicação cria sessão/token
```

---

# Quando utilizar?

Utilize OpenID Connect quando:

- Precisa login social.
- Possui múltiplas aplicações.
- Precisa de autenticação padronizada.
- Quer delegar gerenciamento de usuários.

---

# Erros comuns

- Usar OAuth2 pensando que ele identifica usuário.
- Não validar corretamente o ID Token.
- Confiar em informações sem verificar assinatura.

---

# Boas práticas

- Utilizar provedores confiáveis.
- Validar tokens corretamente.
- Utilizar HTTPS.
- Definir escopos necessários.
- Não armazenar informações sensíveis no token.

---

# Cola rápida

### OpenID Connect

Camada de autenticação sobre OAuth2.

---

### Diferença

```text
OAuth2

↓

Autorização


OpenID Connect

↓

Autenticação
```

---

### Tokens

```text
Access Token

↓

Acessar API


ID Token

↓

Identificar usuário
```

---

# Resumo

OpenID Connect permite autenticar usuários utilizando o padrão OAuth2, adicionando informações de identidade através de tokens.

Fluxo:

```text
Usuário

↓

OpenID Provider

↓

Tokens

↓

Aplicação identifica usuário
```
```