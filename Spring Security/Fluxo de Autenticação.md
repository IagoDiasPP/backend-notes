# Fluxo de Autenticação

**Objetivo:** Entender todo o fluxo de autenticação utilizando Spring Security e JWT, desde o login do usuário até o acesso aos endpoints protegidos.

---

# Visão geral

Em uma API REST utilizando Spring Security com JWT, o processo possui duas etapas principais:

1. Autenticação inicial.
2. Autorização das próximas requisições.

Fluxo geral:

```text
Usuário

↓

Login

↓

Validação das credenciais

↓

Geração do JWT

↓

Envio do token nas requisições

↓

Spring Security valida acesso
```

---

# Fluxo de Login

O usuário envia suas credenciais para o endpoint de autenticação.

Exemplo:

```http
POST /v1/auth/login
```

Dados enviados:

```json
{
    "email": "usuario@email.com",
    "password": "123456"
}
```

---

# Etapa 1 - Controller recebe login

O Controller recebe os dados enviados pelo usuário.

Responsabilidade:

- Receber requisição.
- Chamar o serviço de autenticação.
- Retornar resposta.

Exemplo:

```java
@PostMapping("/login")
public ResponseEntity<TokenResponseDto> login(
        @RequestBody LoginRequestDto dto) {

    return ResponseEntity.ok(
            authService.login(dto)
    );
}
```

---

# Etapa 2 - AuthenticationManager valida usuário

O Service envia as credenciais para o Spring Security.

Exemplo:

```java
authenticationManager.authenticate(
        new UsernamePasswordAuthenticationToken(
                email,
                password
        )
);
```

Fluxo:

```text
AuthenticationManager

↓

AuthenticationProvider

↓

UserDetailsService

↓

Busca usuário

↓

PasswordEncoder valida senha
```

---

# Etapa 3 - Usuário autenticado

Caso a senha esteja correta:

```text
Authentication

↓

Usuário autenticado
```

O Spring cria um objeto contendo:

- Usuário.
- Authorities.
- Estado da autenticação.

---

# Etapa 4 - Geração do JWT

Após a autenticação, a aplicação gera um token.

Fluxo:

```text
Usuário autenticado

↓

JwtService

↓

JWT criado

↓

Token retornado ao cliente
```

Resposta:

```json
{
    "token": "eyJhbGciOiJIUzI1...",
    "expiresIn": 86400000
}
```

---

# Fluxo das requisições protegidas

Após receber o token, o cliente envia em todas as requisições protegidas.

Exemplo:

```http
GET /v1/alunos

Authorization: Bearer eyJhbGciOiJIUzI1...
```

---

# Etapa 1 - JwtAuthenticationFilter

O filtro intercepta a requisição.

Fluxo:

```text
Request

↓

JwtAuthenticationFilter

↓

Captura Authorization Header

↓

Extrai JWT
```

---

# Etapa 2 - Validação do token

O filtro verifica:

- Assinatura.
- Expiração.
- Usuário.

Fluxo:

```text
JWT recebido

↓

JwtService valida

↓

Token válido

↓

Usuário identificado
```

---

# Etapa 3 - SecurityContext

Após validar o token, o Spring registra o usuário autenticado.

Exemplo:

```java
SecurityContextHolder
        .getContext()
        .setAuthentication(authentication);
```

Agora a aplicação sabe:

```text
Usuário autenticado:

email@email.com

ROLE_ADMIN
```

---

# Etapa 4 - Autorização

Antes de executar o Controller, o Spring verifica as permissões.

Exemplo:

```java
@PreAuthorize("hasRole('ADMIN')")
@PostMapping
public ResponseEntity<?> create(){

}
```

Fluxo:

```text
Usuário autenticado

↓

Possui ROLE_ADMIN?

↓

Sim → permite

Não → bloqueia
```

---

# Fluxo completo

```text
                    LOGIN

Usuário

↓

POST /v1/auth/login

↓

Controller

↓

AuthenticationManager

↓

AuthenticationProvider

↓

UserDetailsService

↓

PasswordEncoder

↓

Usuário autenticado

↓

JWT gerado

↓

Cliente recebe token



              REQUISIÇÃO PROTEGIDA

Cliente envia JWT

↓

JwtAuthenticationFilter

↓

Validação do token

↓

SecurityContext

↓

Roles/Authorities verificadas

↓

Controller executado
```

---

# Códigos HTTP relacionados

## 200 OK

Autenticação realizada com sucesso.

---

## 401 Unauthorized

Usuário não autenticado.

Exemplo:

```text
Token ausente

ou

Token inválido
```

---

## 403 Forbidden

Usuário autenticado, porém sem permissão.

Exemplo:

```text
Usuário possui ROLE_USER

Tentou acessar ROLE_ADMIN
```

---

# Cola rápida

### Login

```text
Credenciais

↓

AuthenticationManager

↓

JWT
```

---

### Requisição protegida

```text
JWT

↓

JwtAuthenticationFilter

↓

SecurityContext

↓

Autorização
```

---

### Componentes principais

```text
SecurityConfig

AuthenticationManager

UserDetailsService

PasswordEncoder

JwtAuthenticationFilter

JWT
```

---

# Erros comuns

- Gerar JWT antes de validar a senha.
- Esquecer de enviar o token nas requisições.
- Não adicionar o filtro JWT na cadeia de segurança.
- Confundir 401 com 403.
- Colocar regras de autenticação dentro do Controller.

---

# Boas práticas

- Manter autenticação separada da autorização.
- Utilizar JWT com tempo de expiração.
- Proteger endpoints conforme necessidade.
- Não expor informações sensíveis no token.
- Centralizar configurações de segurança.

---

# Resumo

O fluxo de autenticação com Spring Security e JWT funciona em duas etapas:

Login:

```text
Usuário

↓

AuthenticationManager

↓

Validação

↓

JWT
```

Acesso protegido:

```text
JWT

↓

JwtAuthenticationFilter

↓

SecurityContext

↓

Roles/Authorities

↓

Acesso permitido
```

Esse fluxo permite criar APIs REST seguras, escaláveis e sem necessidade de armazenar sessões no servidor.