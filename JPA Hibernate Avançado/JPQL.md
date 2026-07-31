# JPQL

**Objetivo:** Entender como funciona o JPQL e como criar consultas personalizadas utilizando entidades JPA em aplicações Spring Boot.

---

# O que é JPQL?

JPQL (Java Persistence Query Language) é uma linguagem de consulta do JPA utilizada para buscar dados através das entidades Java.

Diferente do SQL, o JPQL trabalha com:

- Classes.
- Atributos das entidades.
- Relacionamentos.

---

# JPQL x SQL

SQL:

```sql
SELECT *
FROM aluno
WHERE nome = 'Iago';
```

JPQL:

```java
SELECT a
FROM Aluno a
WHERE a.nome = 'Iago'
```

Diferença:

SQL consulta:

```text
Tabelas e colunas
```

JPQL consulta:

```text
Entidades e atributos Java
```

---

# Usando JPQL no Spring Data JPA

Normalmente utilizamos JPQL através da anotação:

```java
@Query
```

Exemplo:

```java
@Query("""
    SELECT a
    FROM Aluno a
    WHERE a.nome = :nome
""")
List<Aluno> buscarPorNome(
        @Param("nome") String nome
);
```

---

# SELECT

Define quais entidades serão retornadas.

Exemplo:

```java
SELECT a
FROM Aluno a
```

Significa:

```text
Retornar objetos Aluno
```

---

# WHERE

Utilizado para filtrar resultados.

Exemplo:

```java
SELECT a
FROM Aluno a
WHERE a.id = :id
```

Parâmetro:

```java
@Param("id")
```

Substitui o valor da consulta.

---

# JOIN

JPQL permite trabalhar com relacionamentos entre entidades.

Exemplo:

Entidades:

```text
Aluno

↓

Avaliacoes
```

Consulta:

```java
SELECT a
FROM Aluno a
JOIN a.avaliacoes av
WHERE av.nota > 8
```

---

# JOIN FETCH

O JOIN FETCH é utilizado para carregar relacionamentos junto com a entidade.

Exemplo:

```java
SELECT a
FROM Aluno a
JOIN FETCH a.avaliacoes
```

Resultado:

```text
Aluno

+

Avaliações
```

em uma consulta.

É uma alternativa para evitar problemas como N+1.

---

# Retornando DTOs

JPQL também permite retornar objetos personalizados.

Exemplo:

DTO:

```java
public record AlunoDTO(
        Long id,
        String nome
){}
```

Consulta:

```java
SELECT new AlunoDTO(
    a.id,
    a.nome
)
FROM Aluno a
```

Vantagem:

- Busca somente dados necessários.
- Melhor controle da resposta.

---

# Operadores comuns

## AND

```java
WHERE a.nome = :nome
AND a.ativo = true
```

---

## OR

```java
WHERE a.nome = :nome
OR a.email = :email
```

---

## LIKE

Busca parcial:

```java
WHERE a.nome LIKE %:nome%
```

---

## ORDER BY

Ordenação:

```java
ORDER BY a.nome ASC
```

---

# JPQL com paginação

Pode ser utilizado junto com:

```java
Pageable
```

Exemplo:

```java
Page<Aluno> buscarAtivos(
        Pageable pageable
);
```

O Spring controla:

- Limite.
- Página.
- Ordenação.

---

# Quando utilizar?

Utilize JPQL quando:

- O método derivado do Spring Data não é suficiente.
- Precisa de consultas personalizadas.
- Precisa controlar JOINs.
- Precisa retornar DTOs diretamente.

---

# Erros comuns

- Escrever JPQL usando nomes de tabelas.
- Esquecer que JPQL usa nomes das entidades.
- Fazer consultas complexas sem necessidade.
- Retornar entidades completas quando apenas alguns campos são necessários.

---

# Boas práticas

- Preferir métodos simples do Spring Data quando resolverem.
- Usar DTOs para respostas da API.
- Utilizar JOIN FETCH quando necessário.
- Manter consultas complexas documentadas.
- Evitar consultas gigantes difíceis de manter.

---

# Cola rápida

### JPQL

Linguagem de consulta do JPA baseada em entidades.

---

### SQL

Trabalha com:

```text
Tabelas e colunas
```

---

### JPQL

Trabalha com:

```text
Entidades e atributos
```

---

### @Query

Permite criar consultas personalizadas no Repository.

---

# Resumo

JPQL permite criar consultas utilizando o modelo de objetos do Java em vez do banco diretamente.

Fluxo:

```text
Repository

↓

JPQL

↓

Hibernate transforma em SQL

↓

Banco de dados
```

Ele oferece mais controle sobre consultas mantendo a abstração do JPA.