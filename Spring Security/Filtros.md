# Filtros

**Objetivo:** Entender como os filtros do Spring Security interceptam requisições e como o JwtAuthenticationFilter valida tokens antes de liberar o acesso à API.

---

# O que é?

Filtros são componentes executados antes de uma requisição chegar ao Controller.

No Spring Security, eles fazem parte da cadeia de segurança e permitem realizar ações como:

- Verificar tokens.
- Autenticar usuários.
- Bloquear acessos inválidos.

Fluxo:

```text
Request HTTP

↓

Security Filters

↓

Controller
```

---

# O que é OncePerRequestFilter?

O `OncePerRequestFilter` é uma classe do Spring utilizada para criar filtros que devem ser executados uma única vez por requisição.

Exemplo:

```java
public class JwtAuthenticationFilter 
        extends OncePerRequestFilter {

}
```

Ele é muito utilizado para implementar autenticação utilizando JWT.

---

# JwtAuthenticationFilter

O `JwtAuthenticationFilter` é responsável por:

- Capturar o token enviado pelo cliente.
- Validar o JWT.
- Identificar o usuário.
- Adicionar a autenticação no SecurityContext.

Fluxo:

```text
Cliente envia JWT

↓

JwtAuthenticationFilter

↓

Validação do token

↓

Usuário autenticado

↓

Controller liberado
```

---

# Capturando o token

O JWT é enviado no Header:

```http
Authorization: Bearer token
```

O filtro busca esse valor:

```java
String authHeader =
        request.getHeader("Authorization");
```

---

# Verificando o prefixo Bearer

Antes de validar o token, verificamos se ele possui o formato correto.

Exemplo:

```java
if (authHeader == null ||
        !authHeader.startsWith("Bearer ")) {

    filterChain.doFilter(request, response);
    return;
}
```

O prefixo:

```text
Bearer
```

indica que o valor enviado é um token JWT.

---

# Extraindo o token

Removemos o prefixo:

```java
String token =
        authHeader.substring(7);
```

Resultado:

```text
Bearer eyJhbGciOiJIUzI1...

↓

eyJhbGciOiJIUzI1...
```

---

# Validando o usuário

Após extrair o token, o filtro verifica quem é o usuário.

Exemplo:

```java
String username =
        jwtService.extractUsername(token);
```

Depois:

```java
UserDetails userDetails =
        userDetailsService.loadUserByUsername(username);
```

---

# SecurityContext

Após validar o usuário, o Spring precisa saber quem está autenticado.

Para isso utilizamos o:

```java
SecurityContextHolder
```

Exemplo:

```java
UsernamePasswordAuthenticationToken authentication =
        new UsernamePasswordAuthenticationToken(
                userDetails,
                null,
                userDetails.getAuthorities()
        );


SecurityContextHolder
        .getContext()
        .setAuthentication(authentication);
```

A partir desse momento, o usuário é considerado autenticado.

---

# Registrando o filtro

O filtro precisa ser adicionado na cadeia de segurança.

Exemplo:

```java
http.addFilterBefore(
        jwtAuthenticationFilter,
        UsernamePasswordAuthenticationFilter.class
);
```

Isso garante que o JWT seja validado antes do filtro padrão de autenticação.

---

# Fluxo completo do filtro

```text
Cliente

↓

Request com Authorization Bearer JWT

↓

JwtAuthenticationFilter

↓

Extrai token

↓

Valida JWT

↓

Busca usuário

↓

Cria Authentication

↓

SecurityContext

↓

Controller executado
```

---

# Cola rápida

### Filter

Intercepta requisições antes do Controller.

---

### OncePerRequestFilter

Cria filtros executados uma vez por requisição.

---

### JwtAuthenticationFilter

Responsável por validar JWT e autenticar usuários.

---

### SecurityContext

Armazena o usuário autenticado durante a requisição.

---

# Quando utilizar?

Utilize filtros quando precisar:

- Validar JWT.
- Implementar autenticação personalizada.
- Executar lógica antes dos Controllers.
- Interceptar requisições HTTP.

---

# Erros comuns

- Esquecer de adicionar o filtro no SecurityFilterChain.
- Não verificar o prefixo `Bearer`.
- Não limpar ou configurar corretamente o SecurityContext.
- Tentar validar token dentro do Controller.
- Não ignorar endpoints públicos.

---

# Boas práticas

- Manter o filtro apenas com responsabilidade de autenticação.
- Não colocar regras de negócio dentro do filtro.
- Utilizar Services auxiliares para validações.
- Manter a cadeia de filtros organizada.
- Não retornar dados sensíveis em erros de autenticação.

---

# Resumo

Filtros permitem interceptar requisições antes que elas cheguem aos Controllers.

No Spring Security com JWT:

```text
Request

↓

JwtAuthenticationFilter

↓

Validação JWT

↓

SecurityContext

↓

Controller
```

O `JwtAuthenticationFilter` é responsável por transformar um token JWT válido em um usuário autenticado dentro da aplicação.