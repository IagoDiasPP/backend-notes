# Spring Security + JWT

**Objetivo:** Aprender a configurar autenticação e autorização utilizando Spring Security e JWT em uma API REST.

---

## O que é?

O Spring Security é o framework de segurança do ecossistema Spring. Ele permite proteger endpoints, autenticar usuários e controlar permissões.

O JWT (JSON Web Token) é um padrão para transmitir informações de forma segura entre cliente e servidor. Em APIs REST, ele é utilizado para autenticar usuários sem manter sessão no servidor (Stateless).

---

## Quando utilizar?

Utilize Spring Security + JWT quando sua aplicação precisar:

- Autenticar usuários.
- Proteger endpoints da API.
- Trabalhar com autenticação Stateless.
- Controlar permissões através de Roles (ADMIN, ALUNO, etc.).

---

## Configuração

### Dependência Spring Security

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

### Dependência para testes

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

## JWT Dependencies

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
## Exemplo

### SecurityFilterChain

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

    return http
            .csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(session ->
                    session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/v1/auth/**").permitAll()
                    .anyRequest().authenticated())
            .build();
}
```

### Login

```text
POST /v1/auth/login
```

Retorna:

```json
{
  "token": "...",
  "expiresIn": 86400000
}
```

---

## Erros comuns

- Esquecer de adicionar o JwtAuthenticationFilter.
- Não configurar SessionCreationPolicy.STATELESS.
- Não enviar o token no Header Authorization.
- Esquecer o prefixo "Bearer ".
- Configurar incorretamente a chave JWT.

---

## Boas práticas

- Nunca armazenar senhas em texto puro.
- Utilizar BCryptPasswordEncoder.
- Manter a chave JWT em variáveis de ambiente.
- Utilizar @PreAuthorize para autorização.
- Não permitir que usuários escolham suas próprias roles.
- Proteger apenas os endpoints necessários.

---

## Resumo

Spring Security é responsável pela autenticação e autorização da aplicação.

O JWT permite identificar usuários através de tokens, dispensando sessões no servidor e tornando a API Stateless.