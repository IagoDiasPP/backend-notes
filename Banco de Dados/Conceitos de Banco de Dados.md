# Conceitos de Banco de Dados

**Objetivo:** Entender os conceitos fundamentais de banco de dados, sua importância em aplicações e a diferença entre os principais tipos de armazenamento.

---

## O que é?

Um banco de dados é um sistema utilizado para armazenar, organizar e recuperar informações de forma estruturada.

Em aplicações backend, o banco de dados é responsável por persistir informações que precisam continuar existindo mesmo após o encerramento da aplicação.

Exemplo:

Uma API de alunos pode armazenar:

- Nome.
- E-mail.
- Data de nascimento.
- Senha.
- Permissões.

---

## Quando utilizar?

Utilize um banco de dados quando a aplicação precisar:

- Armazenar informações permanentemente.
- Consultar dados posteriormente.
- Atualizar informações existentes.
- Relacionar diferentes tipos de dados.

Exemplos:

- Sistema de usuários.
- Loja virtual.
- Controle de estoque.
- Sistema financeiro.
- APIs REST.

---

## Tipos de Banco de Dados

Existem diferentes tipos de bancos de dados.

Os mais comuns são:

### Banco Relacional (SQL)

Organiza os dados em tabelas com linhas e colunas.

Exemplo:

Tabela `alunos`:

| id | nome | email |
|---|---|---|
| 1 | Iago | iago@email.com |

Características:

- Utiliza SQL.
- Possui relacionamentos entre tabelas.
- Utiliza esquemas definidos.

Exemplos:

- MySQL.
- PostgreSQL.
- Oracle.
- SQL Server.

---

### Banco Não Relacional (NoSQL)

Armazena dados em formatos diferentes das tabelas tradicionais.

Exemplos:

- Documentos JSON.
- Chave e valor.
- Grafos.

Utilizado principalmente quando existe grande volume ou necessidade de flexibilidade.

Exemplo:

```json
{
  "nome": "Iago",
  "idade": 24
}
```

---

## Conceitos importantes

### Tabela

Representa uma entidade do sistema.

Exemplo:

```text
Aluno
Produto
Pedido
Usuário
```

---

### Coluna

Representa uma característica da informação.

Exemplo:

Tabela:

```text
Aluno
```

Colunas:

```text
id
nome
email
dataNascimento
```

---

### Linha (Registro)

Representa um dado armazenado.

Exemplo:

```text
1 | Iago | iago@email.com
```

---

### Chave Primária (Primary Key)

Identifica um registro de forma única.

Exemplo:

```text
id = 1
```

Nenhum outro aluno pode possuir o mesmo id.

---

### Chave Estrangeira (Foreign Key)

Relaciona uma tabela com outra.

Exemplo:

Aluno:

```text
id
nome
```

Endereço:

```text
id
rua
aluno_id
```

O campo `aluno_id` relaciona o endereço ao aluno.

---

## Relacionamentos

Os principais relacionamentos são:

### Um para Um (1:1)

Um registro possui apenas um relacionamento.

Exemplo:

```text
Usuário → Perfil
```

---

### Um para Muitos (1:N)

Um registro possui vários relacionados.

Exemplo:

```text
Aluno → Matrículas
```

---

### Muitos para Muitos (N:N)

Vários registros se relacionam com vários outros.

Exemplo:

```text
Aluno ↔ Curso
```

Normalmente utiliza uma tabela intermediária.

---

## Banco de Dados em aplicações Spring Boot

Em uma aplicação Spring Boot normalmente temos:

```text
Controller

    ↓

Service

    ↓

Repository

    ↓

Banco de Dados
```

O Spring Data JPA facilita a comunicação entre objetos Java e tabelas do banco.

Exemplo:

Classe Java:

```java
@Entity
public class Aluno {

    @Id
    private Integer id;

    private String name;

    private String email;
}
```

Representa uma tabela no banco.

---

## Erros comuns

- Não definir corretamente relacionamentos.
- Armazenar dados duplicados.
- Não utilizar chaves primárias.
- Misturar regra de negócio com acesso ao banco.
- Não realizar backup dos dados.

---

## Boas práticas

- Definir bem a estrutura das tabelas antes de desenvolver.
- Utilizar nomes claros para tabelas e colunas.
- Evitar duplicação de informações.
- Criar relacionamentos corretamente.
- Utilizar migrations para controlar alterações no banco.

---

## Resumo

Banco de dados é responsável por armazenar e organizar informações da aplicação.

Em aplicações backend, bancos relacionais como MySQL e PostgreSQL são amplamente utilizados junto com tecnologias como JPA e Hibernate para facilitar a persistência dos dados.