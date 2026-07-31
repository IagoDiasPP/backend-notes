# OAuth2

**Objetivo:** Entender o que é OAuth2 e como ele permite autorização segura entre aplicações sem compartilhar credenciais.

---

# O que é OAuth2?

OAuth2 (Open Authorization) é um protocolo de autorização utilizado para permitir que uma aplicação acesse recursos de outra aplicação sem precisar compartilhar a senha do usuário.

A ideia principal:

```text
Permitir acesso

↓

Sem entregar a senha
```

---

# Exemplo prático

Um usuário quer usar uma aplicação com login do Google.

Fluxo:

```text
Aplicação

↓

Google autentica usuário

↓

Google retorna autorização

↓

Aplicação acessa dados permitidos
```

---

# Autenticação x Autorização

OAuth2 é focado em:

```text
Autorização
```

Ou seja:

```text
O que uma aplicação pode acessar?
```

Não é responsável diretamente por validar identidade.

---

# Componentes principais

OAuth2 possui alguns participantes:

```text
Resource Owner

Client

Authorization Server

Resource Server
```

---

# Resource Owner

É o usuário dono dos dados.

Exemplo:

```text
Usuário
```

---

# Client

É a aplicação que deseja acessar recursos.

Exemplo:

```text
Aplicação web

Aplicação mobile
```

---

# Authorization Server

Responsável por autenticar o usuário e emitir tokens.

Exemplo:

```text
Google

Keycloak

Auth0
```

---

# Resource Server

É onde estão os recursos protegidos.

Exemplo:

```text
API Spring Boot
```

Ele valida o token recebido.

---

# Fluxo básico

```text
Usuário

↓

Client solicita acesso

↓

Authorization Server autentica

↓

Token gerado

↓

Client acessa API
```

---

# Access Token

É o token utilizado para acessar recursos protegidos.

Exemplo:

```http
Authorization: Bearer token
```

---

# OAuth2 e JWT

Eles podem trabalhar juntos.

Exemplo:

```text
OAuth2

↓

Gera Access Token

↓

Token pode ser JWT
```

OAuth2 define o fluxo de autorização.

JWT define o formato do token.

---

# Quando utilizar?

Utilize OAuth2 quando:

- Precisa login com provedores externos.
- Existem várias aplicações acessando recursos.
- Precisa delegar acesso.
- Trabalha com APIs protegidas.

---

# Erros comuns

- Confundir OAuth2 com JWT.
- Criar fluxo próprio de autorização.
- Expor tokens.
- Não definir escopos corretamente.

---

# Boas práticas

- Utilizar HTTPS.
- Definir permissões mínimas.
- Proteger tokens.
- Usar provedores confiáveis.
- Controlar tempo de expiração.

---

# Cola rápida

### OAuth2

Protocolo de autorização baseado em tokens.

---

### Componentes

```text
Usuário

↓

Client

↓

Authorization Server

↓

Resource Server
```

---

# Resumo

OAuth2 permite que aplicações acessem recursos protegidos através de tokens, sem precisar compartilhar credenciais do usuário.

Fluxo:

```text
Autorização

↓

Token

↓

Acesso ao recurso
```

É muito utilizado em sistemas modernos com APIs, aplicações web e integrações entre serviços.
```