# JPA e Hibernate

**Objetivo:** Entender como o Spring Boot realiza a persistência de dados utilizando JPA e Hibernate, relacionando objetos Java com tabelas do banco de dados.

---

## O que é?

A JPA (Java Persistence API) é uma especificação Java para realizar o mapeamento entre objetos e tabelas de um banco de dados.

O Hibernate é uma das implementações mais utilizadas da JPA.

Em aplicações Spring Boot, normalmente utilizamos:

```text
Spring Data JPA

        ↓

Hibernate

        ↓

JDBC

        ↓

Banco de Dados
```

---

## Quando utilizar?

Utilize JPA/Hibernate quando a aplicação precisar:

- Salvar objetos no banco.
- Buscar informações.
- Atualizar registros.
- Remover dados.
- Trabalhar com entidades relacionadas.

É muito utilizado em:

- APIs REST.
- Sistemas administrativos.
- Sistemas de usuários.
- Aplicações empresariais.

---

# Dependência

Para utilizar JPA no Spring Boot:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

Também é necessário o driver do banco.

Exemplo MySQL:

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
</dependency>
```

---

# Entity

Uma Entity representa uma tabela do banco.

Exemplo:

```java
@Entity
public class Aluno {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private String name;

    private String email;
}
```

---

## Principais anotações

### @Entity

Indica que a classe será uma tabela no banco.

---

### @Id

Define a chave primária.

Exemplo:

```java
@Id
private Integer id;
```

---

### @GeneratedValue

Define como o ID será gerado.

Exemplo:

```java
@GeneratedValue(strategy = GenerationType.IDENTITY)
```

O banco gera automaticamente o valor.

---

### @Column

Permite configurar uma coluna.

Exemplo:

```java
@Column(nullable = false, unique = true)
private String email;
```

---

### @Table

Define configurações da tabela.

Exemplo:

```java
@Table(name = "alunos")
```

---

# Repository

O Repository é responsável pelo acesso aos dados.

Exemplo:

```java
public interface AlunoRepository 
        extends JpaRepository<Aluno, Integer> {

}
```

O Spring fornece métodos automaticamente:

```java
findAll()

findById()

save()

delete()
```

---

# Salvando dados

Exemplo:

```java
Aluno aluno = new Aluno();

aluno.setName("Iago");

alunoRepository.save(aluno);
```

O Hibernate transforma em SQL:

```sql
INSERT INTO aluno(name)
VALUES ('Iago');
```

---

# Buscando dados

Exemplo:

```java
Optional<Aluno> aluno =
        alunoRepository.findById(1);
```

O Hibernate gera:

```sql
SELECT *
FROM aluno
WHERE id = 1;
```

---

# Atualizando dados

Normalmente:

1. Buscar a entidade.
2. Alterar os valores.
3. Salvar novamente.

Exemplo:

```java
Aluno aluno = repository.findById(id)
        .orElseThrow();

aluno.setName("Novo Nome");

repository.save(aluno);
```

---

# Removendo dados

Exemplo:

```java
repository.delete(aluno);
```

Gera:

```sql
DELETE FROM aluno
WHERE id = ?;
```

---

# Configuração básica

Exemplo `application.yml`:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update

    show-sql: true
```

---

## ddl-auto

Define como o Hibernate deve lidar com tabelas.

Opções comuns:

```text
create
```

Cria as tabelas novamente.

```text
update
```

Atualiza a estrutura.

```text
validate
```

Apenas verifica.

```text
none
```

Não altera nada.

Em produção normalmente não é recomendado usar `create` ou `update`.

---

# Erros comuns

- Colocar regra de negócio dentro da Entity.
- Usar Entity diretamente no Controller.
- Esquecer o `@Id`.
- Criar relacionamentos sem entender o impacto.
- Usar `ddl-auto=create` em produção.

---

# Boas práticas

- Utilizar DTOs para entrada e saída de dados.
- Manter regra de negócio no Service.
- Utilizar Repository para acesso ao banco.
- Controlar alterações do banco com migrations.
- Evitar retornar entidades diretamente pela API.

---

# Resumo

JPA/Hibernate facilita o trabalho com banco de dados transformando tabelas em objetos Java.

O fluxo em uma aplicação Spring Boot normalmente é:

```text
Controller

    ↓

Service

    ↓

Repository

    ↓

Entity

    ↓

Banco de Dados
```

Ele reduz código SQL repetitivo, mantendo produtividade e organização no desenvolvimento backend.