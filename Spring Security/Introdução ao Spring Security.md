# Introdução ao Spring Security

**Objetivo:** Entender os conceitos básicos do Spring Security, como autenticação e autorização funcionam e o papel do JWT em APIs REST.

---

# O que é?

Spring Security é o framework de segurança do ecossistema Spring.

Ele é responsável por proteger aplicações, controlando:

- Autenticação.
- Autorização.
- Controle de acesso.
- Proteção de endpoints.

Em uma API REST, ele permite definir quais usuários podem acessar determinados recursos.

---

# Autenticação x Autorização

São conceitos diferentes.

---

## Autenticação

É o processo de verificar quem é o usuário.

Exemplo:

```text
Usuário

↓

Email e senha

↓

Sistema valida os dados

↓

Usuário autenticado
```

Exemplo em uma API:

```http
POST /v1/auth/login
```

O usuário envia suas credenciais e recebe um token.

---

## Autorização

É o processo de verificar o que o usuário pode fazer.

Exemplo:

```text
Usuário autenticado

↓

Possui permissão ADMIN?

↓

Pode acessar recurso protegido
```

Exemplo:

```java
@PreAuthorize("hasRole('ADMIN')")
@PostMapping
public ResponseEntity<?> create() {

}
```

---

# Spring Security em uma API REST

Em aplicações REST, normalmente utilizamos autenticação Stateless.

Isso significa que o servidor não mantém uma sessão do usuário.

O cliente envia o token em cada requisição.

Fluxo:

```text
Cliente

↓

Login com usuário e senha

↓

Servidor valida

↓

Retorna JWT

↓

Cliente envia JWT nas próximas requisições

↓

API valida o token
```

---

# O que é JWT?

JWT (JSON Web Token) é um padrão utilizado para transmitir informações entre cliente e servidor de forma segura.

Em APIs REST, ele é utilizado para identificar usuários sem precisar armazenar sessão no servidor.

Estrutura:

```text
Header

+

Payload

+

Signature
```

Exemplo:

```text
xxxxx.yyyyy.zzzzz
```

---

# Quando utilizar?

Utilize Spring Security + JWT quando a aplicação precisar:

- Autenticar usuários.
- Proteger endpoints.
- Trabalhar com APIs REST.
- Utilizar autenticação Stateless.
- Controlar permissões através de Roles.

Exemplo:

```text
Usuário comum

↓

Acessa seus próprios dados


Administrador

↓

Acessa recursos administrativos
```

---

# Conceitos principais

## Authentication

Representa o usuário autenticado dentro do Spring Security.

---

## Authorization

Define quais recursos o usuário pode acessar.

---

## SecurityContext

Local onde o Spring mantém as informações do usuário autenticado durante uma requisição.

---

## SecurityFilterChain

Define as regras de segurança da aplicação.

Exemplo:

```text
Request

↓

SecurityFilterChain

↓

Validação

↓

Controller
```

---

# Cola rápida

### Spring Security

Framework responsável pela segurança da aplicação.

---

### Autenticação

↓

Quem é o usuário?

---

### Autorização

↓

O que o usuário pode acessar?

---

### JWT

Token utilizado para identificar usuários em APIs Stateless.

---

### Stateless

O servidor não guarda sessão do usuário.

---

# Erros comuns

- Confundir autenticação com autorização.
- Criar autenticação sem proteger endpoints.
- Utilizar sessão em APIs que trabalham com JWT.
- Armazenar informações sensíveis dentro do token.

---

# Boas práticas

- Utilizar HTTPS para proteger o envio do token.
- Nunca armazenar senhas em texto puro.
- Definir permissões de forma clara.
- Manter a chave JWT protegida.
- Aplicar o princípio do menor privilégio.

---

# Resumo

Spring Security é responsável por proteger a aplicação através de autenticação e autorização.

Em APIs REST, uma abordagem comum é utilizar JWT para autenticar usuários de forma Stateless.

Fluxo:

```text
Usuário

↓

Login

↓

JWT

↓

Requisições protegidas

↓

Spring Security valida acesso
```