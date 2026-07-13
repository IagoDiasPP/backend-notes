# Configuração do Spring Security

**Objetivo:** Aprender a configurar o Spring Security em uma API REST utilizando SecurityFilterChain e definir as regras de acesso dos endpoints.

---

# Dependência

Para utilizar o Spring Security em uma aplicação Spring Boot, adicionamos:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

---

# Dependência para testes

Para testar recursos de segurança:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

---

# SecurityFilterChain

O `SecurityFilterChain` define como as requisições serão protegidas.

Ele configura:

- Quais endpoints são públicos.
- Quais endpoints precisam de autenticação.
- Como a sessão será gerenciada.
- Quais proteções do Spring Security serão utilizadas.

Exemplo:

```java
@Bean
public SecurityFilterChain securityFilterChain(
        HttpSecurity http) throws Exception {

    return http
            .csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(session ->
                    session.sessionCreationPolicy(
                            SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/v1/auth/**")
                    .permitAll()
                    .anyRequest()
                    .authenticated())
            .build();
}
```

---

# CSRF

CSRF (Cross-Site Request Forgery) é uma proteção contra requisições maliciosas feitas utilizando uma sessão autenticada.

Em APIs REST que utilizam JWT, normalmente desabilitamos:

```java
.csrf(AbstractHttpConfigurer::disable)
```

Motivo:

O JWT é enviado manualmente pelo cliente através do Header:

```http
Authorization: Bearer token
```

A aplicação não depende de sessão e cookies.

---

# SessionCreationPolicy

Define como o Spring Security deve gerenciar sessões.

Em APIs com JWT utilizamos:

```java
SessionCreationPolicy.STATELESS
```

Isso significa:

```text
Usuário faz login

↓

Recebe JWT

↓

Envia o token em cada requisição

↓

Servidor não mantém sessão
```

---

# Liberando endpoints públicos

Alguns endpoints precisam ser acessados sem autenticação.

Exemplo:

```java
.requestMatchers("/v1/auth/**")
.permitAll()
```

No projeto:

```text
/v1/auth/login

↓

Acesso público
```

---

# Protegendo endpoints

Todos os endpoints não liberados podem exigir autenticação:

```java
.anyRequest()
.authenticated()
```

Exemplo:

```text
GET /v1/alunos

↓

Necessita JWT válido
```

---

# Autorização por endpoint

Também podemos controlar acesso diretamente nos endpoints.

Exemplo:

```java
@PreAuthorize("hasRole('ADMIN')")
@PostMapping
public ResponseEntity<?> create() {

}
```

A configuração para utilizar essa funcionalidade será feita com:

```java
@EnableMethodSecurity
```

---

# EnableMethodSecurity

Permite utilizar anotações de autorização nos métodos.

Exemplo:

```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {

}
```

Agora podemos utilizar:

```java
@PreAuthorize("hasRole('ADMIN')")
```

---

# Fluxo da configuração

```text
Request HTTP

↓

SecurityFilterChain

↓

Verifica regras de acesso

↓

Permite ou bloqueia

↓

Controller
```

---

# Cola rápida

### SecurityFilterChain

Define as regras de segurança da aplicação.

---

### STATELESS

API não mantém sessão do usuário.

---

### permitAll()

Libera acesso sem autenticação.

---

### authenticated()

Exige usuário autenticado.

---

### @EnableMethodSecurity

Permite controle de acesso por anotações.

---

# Quando utilizar?

Utilize essa configuração quando:

- A aplicação utiliza Spring Security.
- A API utiliza JWT.
- Existem endpoints públicos e privados.
- É necessário controlar acesso aos recursos.

---

# Erros comuns

- Esquecer de configurar `STATELESS` em APIs JWT.
- Bloquear o endpoint de login.
- Esquecer `@EnableMethodSecurity` ao usar `@PreAuthorize`.
- Deixar todos os endpoints públicos.

---

# Boas práticas

- Liberar apenas endpoints necessários.
- Manter configurações de segurança centralizadas.
- Utilizar JWT em APIs Stateless.
- Aplicar permissões próximas das regras de acesso.
- Manter a SecurityConfig organizada.

---

# Resumo

A configuração do Spring Security define como a aplicação controla o acesso aos endpoints.

Fluxo:

```text
SecurityFilterChain

↓

Regras de acesso

↓

Autenticação

↓

Autorização

↓

Controller
```

Em APIs REST com JWT, a configuração normalmente utiliza `STATELESS`, endpoints públicos específicos e autenticação obrigatória nos demais recursos.