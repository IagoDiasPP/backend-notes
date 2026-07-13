# AuthenticationManager

**Objetivo:** Entender o papel do AuthenticationManager no processo de autenticação do Spring Security e como ele valida as credenciais do usuário durante o login.

---

# O que é?

O `AuthenticationManager` é o componente responsável por realizar a autenticação dentro do Spring Security.

Ele recebe as credenciais do usuário e coordena o processo de validação.

Fluxo:

```text
Usuário

↓

Email e senha

↓

AuthenticationManager

↓

Usuário autenticado
```

---

# Responsabilidade

O AuthenticationManager é responsável por:

- Receber uma tentativa de autenticação.
- Encaminhar para o AuthenticationProvider.
- Validar usuário e senha.
- Retornar um objeto Authentication autenticado.

Ele não busca diretamente usuários no banco.

---

# Authentication

No Spring Security, a autenticação é representada pelo objeto:

```java
Authentication
```

Ele contém informações como:

- Usuário autenticado.
- Credenciais.
- Authorities.
- Estado da autenticação.

Exemplo:

```java
Authentication authentication =
        authenticationManager.authenticate(
                authenticationToken
        );
```

---

# UsernamePasswordAuthenticationToken

Durante o login, criamos um objeto contendo as credenciais informadas pelo usuário.

Exemplo:

```java
UsernamePasswordAuthenticationToken token =
        new UsernamePasswordAuthenticationToken(
                email,
                senha
        );
```

Esse objeto é enviado para o AuthenticationManager.

---

# Realizando autenticação no login

Exemplo:

```java
Authentication authentication =
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        email,
                        password
                )
        );
```

Se as informações forem válidas:

```text
Usuário autenticado
```

Caso contrário:

```text
BadCredentialsException
```

---

# AuthenticationProvider

O AuthenticationManager delega a autenticação para um:

```text
AuthenticationProvider
```

Ele sabe como validar as credenciais.

Fluxo:

```text
AuthenticationManager

↓

AuthenticationProvider

↓

UserDetailsService

↓

PasswordEncoder
```

---

# DaoAuthenticationProvider

O provider mais utilizado com banco de dados é:

```java
DaoAuthenticationProvider
```

Ele utiliza:

- UserDetailsService para buscar usuário.
- PasswordEncoder para comparar senha.

Fluxo:

```text
Email informado

↓

UserDetailsService busca usuário

↓

PasswordEncoder compara senha

↓

Authentication retornado
```

---

# UserDetailsService

O `UserDetailsService` é responsável por carregar o usuário.

Exemplo:

```java
@Service
public class CustomUserDetailsService
        implements UserDetailsService {

}
```

Método principal:

```java
loadUserByUsername()
```

Exemplo:

```java
@Override
public UserDetails loadUserByUsername(
        String username) {

    return userRepository
            .findByEmail(username)
            .orElseThrow();

}
```

---

# Configuração do AuthenticationManager

Normalmente ele é exposto como Bean:

```java
@Bean
public AuthenticationManager authenticationManager(
        AuthenticationConfiguration configuration)
        throws Exception {

    return configuration.getAuthenticationManager();

}
```

---

# Fluxo no projeto

Login:

```text
POST /v1/auth/login

↓

Controller recebe email e senha

↓

AuthenticationManager.authenticate()

↓

AuthenticationProvider

↓

UserDetailsService busca usuário

↓

PasswordEncoder valida senha

↓

Authentication retornado

↓

JWT gerado
```

---

# Cola rápida

### AuthenticationManager

Responsável por iniciar o processo de autenticação.

---

### AuthenticationProvider

Executa a validação das credenciais.

---

### UserDetailsService

Busca o usuário no banco.

---

### PasswordEncoder

Compara a senha.

---

# Quando utilizar?

Utilize AuthenticationManager quando:

- Existe login com usuário e senha.
- A aplicação utiliza Spring Security.
- É necessário autenticar usuários manualmente.

---

# Erros comuns

- Tentar validar senha manualmente no Controller.
- Buscar usuário diretamente no endpoint de login.
- Esquecer de configurar UserDetailsService.
- Não configurar PasswordEncoder.
- Criar lógica de autenticação fora do Spring Security.

---

# Boas práticas

- Deixar o Spring Security controlar a autenticação.
- Utilizar UserDetailsService para buscar usuários.
- Utilizar PasswordEncoder para senhas.
- Manter Controller responsável apenas por receber dados.
- Gerar JWT somente após autenticação bem-sucedida.

---

# Resumo

O AuthenticationManager é o ponto central do processo de autenticação no Spring Security.

Fluxo:

```text
Credenciais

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
```

Ele permite que o Spring Security controle todo o processo de validação de usuários de forma organizada.