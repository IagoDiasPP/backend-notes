# Relacionamentos JPA

**Objetivo:** Entender como representar relacionamentos entre tabelas do banco de dados utilizando entidades Java com JPA/Hibernate.

---

## O que é?

Relacionamentos JPA permitem representar ligações entre entidades Java que correspondem aos relacionamentos entre tabelas no banco de dados.

Exemplo:

Banco:

```text
aluno

id
nome


matricula

id
aluno_id
```

Java:

```text
Aluno

    ↓

Matricula
```

---

## Quando utilizar?

Utilize relacionamentos quando uma entidade depender ou possuir ligação com outra.

Exemplos:

- Usuário possui Roles.
- Aluno possui Matrículas.
- Pedido possui Produtos.
- Cliente possui Endereços.

---

# Principais tipos de relacionamento

## @OneToOne (Um para Um)

Um registro se relaciona com apenas outro registro.

Exemplo:

```text
Usuário

    1

Perfil

    1
```

Exemplo:

```java
@OneToOne
private Perfil perfil;
```

---

## @ManyToOne (Muitos para Um)

Muitos registros pertencem a um único registro.

É um dos relacionamentos mais utilizados.

Exemplo:

```text
Vários pedidos

        ↓

Um cliente
```

Java:

```java
@ManyToOne
@JoinColumn(name = "cliente_id")
private Cliente cliente;
```

Banco:

```text
pedido

id
cliente_id
```

---

## @OneToMany (Um para Muitos)

Um registro possui vários relacionados.

Exemplo:

```text
Cliente

   ↓

Pedidos
```

Java:

```java
@OneToMany(mappedBy = "cliente")
private List<Pedido> pedidos;
```

---

## @ManyToMany (Muitos para Muitos)

Vários registros possuem vários relacionados.

Exemplo:

```text
Aluno

 ↔

Curso
```

No banco normalmente é criada uma tabela intermediária.

Exemplo:

```text
aluno_curso

aluno_id
curso_id
```

Java:

```java
@ManyToMany
@JoinTable(
    name = "aluno_curso",
    joinColumns = @JoinColumn(name = "aluno_id"),
    inverseJoinColumns = @JoinColumn(name = "curso_id")
)
private Set<Curso> cursos;
```

---

# Anotações importantes

## @JoinColumn

Define a coluna que possui a chave estrangeira.

Exemplo:

```java
@JoinColumn(name = "aluno_id")
```

Representa:

```text
aluno_id → id da tabela aluno
```

---

## mappedBy

Indica o lado que não controla a relação.

Exemplo:

```java
@OneToMany(mappedBy = "cliente")
private List<Pedido> pedidos;
```

A chave estrangeira está em `Pedido`.

---

## Cascade

Define como alterações serão propagadas.

Exemplo:

```java
@OneToMany(cascade = CascadeType.ALL)
private List<Item> itens;
```

Pode fazer operações no pai afetarem os filhos.

Tipos comuns:

```text
PERSIST

MERGE

REMOVE

ALL
```

---

## Fetch

Define quando os dados relacionados serão carregados.

### LAZY

Carrega somente quando necessário.

```java
fetch = FetchType.LAZY
```

Normalmente recomendado.

---

### EAGER

Carrega junto com a entidade principal.

```java
fetch = FetchType.EAGER
```

Pode causar consultas desnecessárias.

---

# Exemplo prático: Usuário e Roles

No projeto de Security:

Um usuário pode possuir várias roles:

```java
@ManyToMany(fetch = FetchType.EAGER)
@JoinTable(
    name = "aluno_roles",
    joinColumns = @JoinColumn(name = "aluno_id"),
    inverseJoinColumns = @JoinColumn(name = "role_id")
)
private Set<RoleEntity> roles;
```

Banco:

```text
aluno

id
email


role

id
name


aluno_roles

aluno_id
role_id
```

---

# Erros comuns

- Criar relacionamentos sem entender o banco.
- Usar `EAGER` em tudo.
- Criar loops infinitos ao retornar entidades no JSON.
- Usar `CascadeType.ALL` sem necessidade.
- Não saber qual lado é o dono da relação.

---

# Boas práticas

- Pensar primeiro no modelo do banco.
- Utilizar DTOs para evitar problemas de serialização.
- Preferir `LAZY` quando possível.
- Definir claramente o lado dono da relação.
- Evitar retornar entidades diretamente pela API.

---

# Resumo

Os principais relacionamentos JPA são:

```text
@OneToOne

@ManyToOne

@OneToMany

@ManyToMany
```

Eles permitem que objetos Java representem os relacionamentos existentes no banco de dados.

Entender relacionamentos é essencial para construir APIs REST com Spring Boot e JPA.