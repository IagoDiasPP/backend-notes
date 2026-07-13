# JWT

**Objetivo:** Entender como funciona o JWT e como ele é utilizado para autenticar usuários em APIs REST utilizando Spring Security.

---

# O que é?

JWT (JSON Web Token) é um padrão utilizado para transmitir informações entre cliente e servidor através de um token.

Em APIs REST, ele é utilizado para autenticação Stateless, onde o servidor não precisa armazenar a sessão do usuário.

Fluxo:

```text
Usuário

↓

Login com email e senha

↓

Servidor valida dados

↓

Gera JWT

↓

Cliente armazena token

↓

Envia token nas próximas requisições
```

---

# Estrutura do JWT

Um JWT possui três partes:

```text
Header

.

Payload

.

Signature
```

Exemplo:

```text
xxxxx.yyyyy.zzzzz
```

---

## Header

Contém informações sobre o token.

Exemplo:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

---

## Payload

Contém os dados do usuário e informações do token.

Exemplo:

```json
{
  "sub": "usuario@email.com",
  "iat": 1710000000,
  "exp": 1710086400
}
```

---

## Signature

É utilizada para garantir que o token não foi alterado.

Ela é criada utilizando:

- Header.
- Payload.
- Chave secreta.

---

# Dependências

Para trabalhar com JWT utilizando a biblioteca JJWT:

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>

<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>

<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

---

# Gerando um JWT

Após o usuário ser autenticado, a aplicação gera um token.

Exemplo:

```java
String token = Jwts.builder()
        .subject(user.getUsername())
        .issuedAt(new Date())
        .expiration(new Date(System.currentTimeMillis()
                + expiration))
        .signWith(secretKey)
        .compact();
```

O token gerado será enviado para o cliente.

Resposta:

```json
{
    "token": "eyJhbGciOiJIUzI1...",
    "expiresIn": 86400000
}
```

---

# Claims

Claims são informações armazenadas dentro do Payload.

Exemplos:

```text
sub

↓

Usuário identificado pelo token
```

---

```text
exp

↓

Data de expiração
```

---

```text
iat

↓

Data de criação
```

---

# Validando um JWT

Antes de liberar uma requisição protegida, o token precisa ser validado.

A validação verifica:

- Se o token possui assinatura válida.
- Se não expirou.
- Se pertence ao usuário correto.

Fluxo:

```text
Token recebido

↓

Validação da assinatura

↓

Verificação da expiração

↓

Usuário autenticado
```

---

# Onde enviar o JWT?

O padrão utilizado é o Header Authorization.

Exemplo:

```http
Authorization: Bearer eyJhbGciOiJIUzI1...
```

O prefixo:

```text
Bearer
```

informa que o valor enviado é um token de autenticação.

---

# Chave JWT

A chave utilizada para assinar o token deve ser protegida.

Evite:

```java
private String secret = "123456";
```

Prefira:

```text
Variável de ambiente

ou

application.properties
```

Exemplo:

```properties
jwt.secret=${JWT_SECRET}
```

---

# JWT no projeto

Fluxo utilizado:

```text
POST /v1/auth/login

↓

Usuário envia credenciais

↓

AuthenticationManager valida

↓

JWT é gerado

↓

Cliente recebe token
```

---

# Cola rápida

### JWT

Token utilizado para autenticação Stateless.

---

### Estrutura

```text
Header

Payload

Signature
```

---

### Principais informações

```text
sub → usuário

iat → criação

exp → expiração
```

---

### Envio

```http
Authorization: Bearer token
```

---

### Responsabilidade

↓

Identificar o usuário autenticado nas requisições.

---

# Quando utilizar?

Utilize JWT quando:

- A aplicação possui autenticação de usuários.
- É uma API REST.
- Não deseja manter sessão no servidor.
- Precisa escalar a aplicação facilmente.

---

# Erros comuns

- Colocar informações sensíveis dentro do Payload.
- Não configurar expiração do token.
- Expor a chave secreta.
- Esquecer o prefixo `Bearer`.
- Aceitar tokens expirados.

---

# Boas práticas

- Utilizar uma chave secreta segura.
- Definir tempo de expiração.
- Armazenar a chave em variável de ambiente.
- Validar assinatura e expiração.
- Utilizar HTTPS.

---

# Resumo

JWT permite autenticar usuários sem armazenar sessão no servidor.

Fluxo:

```text
Login

↓

Autenticação

↓

Geração do JWT

↓

Cliente envia token

↓

Spring Security valida

↓

Acesso liberado
```

Em aplicações Spring Security, o JWT é utilizado junto aos filtros de segurança para identificar usuários em cada requisição.