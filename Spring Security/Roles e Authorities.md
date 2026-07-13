# Roles e Authorities

**Objetivo:** Entender como o Spring Security controla permissões de usuários utilizando Roles e Authorities.

---

# O que é?

Roles e Authorities são formas de controlar o acesso dos usuários dentro da aplicação.

Depois que o usuário é autenticado, o Spring Security verifica quais permissões ele possui antes de liberar determinados recursos.

Fluxo:

```text
Usuário autenticado

↓

Possui permissão?

↓

Acesso permitido ou negado
```

---

# Authentication x Authorization

A autenticação responde:

```text
Quem é o usuário?
```

Exemplo:

```text
João realizou login
```

---

A autorização responde:

```text
O que esse usuário pode acessar?
```

Exemplo:

```text
João pode criar usuários?

João pode acessar área administrativa?
```

---

# Roles

Roles representam funções ou perfis de usuários.

Exemplos:

```text
ADMIN

USER

ALUNO

PROFESSOR
```

No Spring Security, Roles normalmente utilizam o prefixo:

```text
ROLE_
```

Exemplo:

```text
ROLE_ADMIN
```

---

# Authorities

Authorities representam permissões específicas.

Exemplos:

```text
USER_CREATE

USER_DELETE

REPORT_VIEW
```

Diferente de Roles, não possuem obrigatoriamente o prefixo:

```text
ROLE_
```

---

# Diferença entre Role e Authority

Role:

```text
Representa um grupo de permissões.
```

Exemplo:

```text
ADMIN
```

Authority:

```text
Representa uma permissão específica.
```

Exemplo:

```text
DELETE_USER
```

Uma aplicação pode utilizar:

```text
ADMIN

↓

USER_CREATE

USER_DELETE

REPORT_VIEW
```

---

# hasRole()

Utilizado para verificar Roles.

Exemplo:

```java
@PreAuthorize("hasRole('ADMIN')")
@PostMapping
public ResponseEntity<?> create() {

}
```

O Spring procura:

```text
ROLE_ADMIN
```

automaticamente.

---

# hasAuthority()

Utilizado para verificar permissões específicas.

Exemplo:

```java
@PreAuthorize("hasAuthority('USER_CREATE')")
@PostMapping
public ResponseEntity<?> create() {

}
```

Nesse caso o valor precisa existir exatamente:

```text
USER_CREATE
```

---

# Configurando Method Security

Para utilizar:

```java
@PreAuthorize
```

é necessário habilitar:

```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {

}
```

---

# Exemplo no projeto

Um endpoint protegido:

```java
@PreAuthorize("hasRole('ADMIN')")
@PostMapping
public ResponseEntity<AlunoResponseDto> create(
        @Valid @RequestBody AlunoCreateDto dto) {

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(alunoService.create(dto));

}
```

Fluxo:

```text
Usuário envia requisição

↓

Spring Security verifica Role

↓

ROLE_ADMIN?

↓

Permite acesso
```

---

# Armazenando Roles no usuário

Normalmente o usuário possui uma informação de permissão.

Exemplo:

```java
@Entity
public class User {

    private String username;

    private String password;

    private Role role;

}
```

---

# UserDetails e Authorities

O Spring Security utiliza:

```java
UserDetails
```

para saber quais permissões o usuário possui.

Exemplo:

```java
@Override
public Collection<? extends GrantedAuthority> 
getAuthorities() {

    return List.of(
        new SimpleGrantedAuthority(
            "ROLE_" + role.name()
        )
    );
}
```

---

# Fluxo de autorização

```text
Login

↓

JWT gerado

↓

Usuário envia token

↓

Filtro autentica usuário

↓

Spring recupera Authorities

↓

@PreAuthorize verifica permissão

↓

Acesso liberado
```

---

# Cola rápida

### Role

Grupo de permissões.

Exemplo:

```text
ADMIN
```

---

### Authority

Permissão específica.

Exemplo:

```text
USER_DELETE
```

---

### hasRole()

Verifica Roles.

```java
hasRole('ADMIN')
```

---

### hasAuthority()

Verifica permissões.

```java
hasAuthority('USER_DELETE')
```

---

# Quando utilizar?

Utilize Roles quando:

- Existem diferentes tipos de usuários.
- O acesso é baseado em perfis.

Exemplo:

```text
ADMIN

USER
```

Utilize Authorities quando:

- É necessário controle mais detalhado.

Exemplo:

```text
CRIAR_USUARIO

EXCLUIR_USUARIO
```

---

# Erros comuns

- Confundir Role com Authority.
- Esquecer o prefixo `ROLE_`.
- Usar `hasRole` esperando uma Authority.
- Permitir que usuários escolham suas próprias Roles.
- Colocar regras de permissão no Controller sem necessidade.

---

# Boas práticas

- Definir permissões de forma clara.
- Nunca confiar na Role enviada pelo cliente.
- Centralizar regras de autorização.
- Utilizar `@PreAuthorize` quando fizer sentido.
- Aplicar o princípio do menor privilégio.

---

# Resumo

Roles e Authorities controlam o que cada usuário pode acessar dentro da aplicação.

Fluxo:

```text
Usuário autenticado

↓

Authorities carregadas

↓

Spring Security verifica permissão

↓

Acesso permitido ou negado
```

Roles representam perfis de usuário, enquanto Authorities representam permissões específicas.