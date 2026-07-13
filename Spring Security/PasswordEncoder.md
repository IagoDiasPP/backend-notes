# PasswordEncoder

**Objetivo:** Entender como o Spring Security protege senhas utilizando hash e como configurar o PasswordEncoder com BCrypt.

---

# O que é?

PasswordEncoder é o componente do Spring Security responsável por realizar a criptografia (hash) e comparação de senhas.

Ele é utilizado para evitar que senhas sejam armazenadas em texto puro no banco de dados.

Exemplo incorreto:

```text
Banco de Dados

email: usuario@email.com

senha: 123456
```

Exemplo correto:

```text
Banco de Dados

email: usuario@email.com

senha: $2a$10$8Kj3...
```

---

# Por que utilizar?

Senhas nunca devem ser armazenadas diretamente.

Caso o banco de dados seja exposto, senhas em texto puro podem comprometer todos os usuários.

O PasswordEncoder permite:

- Gerar hashes seguros.
- Comparar senha informada com senha armazenada.
- Proteger credenciais dos usuários.

---

# BCrypt

O algoritmo mais utilizado com Spring Security é o:

```text
BCrypt
```

Características:

- Gera hashes diferentes para a mesma senha.
- Possui salt automático.
- É resistente a ataques de força bruta.

Exemplo:

Senha:

```text
123456
```

Pode gerar:

```text
$2a$10$abc123...
```

Outra execução pode gerar:

```text
$2a$10$xyz789...
```

Mesmo com a mesma senha, o resultado é diferente.

---

# Dependência

O PasswordEncoder já está disponível através do:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Não é necessário adicionar uma biblioteca separada.

---

# Configurando PasswordEncoder

Criamos um Bean no Spring:

```java
@Bean
public PasswordEncoder passwordEncoder() {

    return new BCryptPasswordEncoder();

}
```

Agora o Spring consegue disponibilizar esse componente para a aplicação.

---

# Utilizando no cadastro

Ao criar um usuário, a senha deve ser convertida antes de salvar.

Exemplo:

```java
String senhaCriptografada =
        passwordEncoder.encode(
                senha
        );
```

Antes:

```text
Senha recebida:

123456
```

Depois:

```text
Banco:

$2a$10$8Kj3...
```

---

# Comparando senhas no login

Durante o login, o Spring compara:

Senha informada:

```text
123456
```

Com:

Senha salva no banco:

```text
$2a$10$8Kj3...
```

Utilizando:

```java
passwordEncoder.matches(
        senhaInformada,
        senhaBanco
);
```

Resultado:

```text
true

ou

false
```

---

# Fluxo no projeto

Cadastro:

```text
Usuário informa senha

↓

PasswordEncoder.encode()

↓

Senha criptografada

↓

Salva no banco
```

Login:

```text
Usuário informa senha

↓

AuthenticationManager

↓

PasswordEncoder compara

↓

Usuário autenticado
```

---

# PasswordEncoder no Spring Security

Normalmente ele é utilizado junto com:

```text
AuthenticationManager

↓

AuthenticationProvider

↓

UserDetailsService

↓

PasswordEncoder
```

Cada componente possui uma responsabilidade.

---

# Cola rápida

### PasswordEncoder

Responsável por proteger e comparar senhas.

---

### BCryptPasswordEncoder

Implementação mais utilizada.

---

### encode()

Gera o hash da senha.

```java
encode()
```

---

### matches()

Compara senha informada com hash salvo.

```java
matches()
```

---

# Quando utilizar?

Utilize PasswordEncoder quando:

- A aplicação possui usuários.
- Existe login com senha.
- É necessário armazenar credenciais.

---

# Erros comuns

- Salvar senha em texto puro.
- Criar seu próprio algoritmo de hash.
- Usar o mesmo hash manualmente para todos usuários.
- Comparar senhas utilizando `equals()`.
- Retornar a senha nas respostas da API.

---

# Boas práticas

- Utilizar BCrypt.
- Nunca retornar senhas em DTOs.
- Gerar um novo hash para cada senha.
- Manter o PasswordEncoder como Bean.
- Deixar o Spring Security realizar a comparação durante autenticação.

---

# Resumo

PasswordEncoder protege as senhas dos usuários através de hash seguro.

Fluxo:

```text
Cadastro

↓

PasswordEncoder.encode()

↓

Hash salvo no banco


Login

↓

PasswordEncoder.matches()

↓

Usuário autenticado
```

No Spring Security, o BCryptPasswordEncoder é a implementação mais utilizada para armazenar senhas de forma segura.