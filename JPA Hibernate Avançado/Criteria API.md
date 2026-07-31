# Criteria API

**Objetivo:** Entender como funciona a Criteria API do JPA e como criar consultas dinâmicas utilizando Java em vez de escrever consultas manualmente.

---

# O que é Criteria API?

Criteria API é uma forma programática de criar consultas JPA utilizando código Java.

Diferente do JPQL, onde escrevemos a consulta em texto, a Criteria API monta a consulta através de objetos.

---

# JPQL x Criteria API

JPQL:

```java
@Query("""
    SELECT a
    FROM Aluno a
    WHERE a.nome = :nome
""")
```

Criteria API:

```java
criteriaBuilder
    .equal(root.get("nome"), nome);
```

Diferença:

| JPQL | Criteria API |
|-|-|
| Consulta escrita como texto | Consulta criada com Java |
| Mais simples de ler | Mais flexível |
| Melhor para consultas fixas | Melhor para consultas dinâmicas |

---

# Quando utilizar?

A Criteria API é útil principalmente quando a consulta muda conforme os filtros enviados pelo usuário.

Exemplo:

Uma tela de busca de alunos permite filtrar por:

- Nome.
- Idade.
- Curso.
- Status.

Nem todos os filtros serão enviados.

Consulta dinâmica:

```text
Usuário informa nome

↓

Adiciona filtro nome


Usuário informa curso

↓

Adiciona filtro curso
```

---

# Principais componentes

A Criteria API possui três componentes principais:

---

# CriteriaBuilder

Responsável por criar a estrutura da consulta.

Exemplo:

```java
CriteriaBuilder cb =
        entityManager.getCriteriaBuilder();
```

---

# CriteriaQuery

Representa a consulta que será criada.

Exemplo:

```java
CriteriaQuery<Aluno> query =
        cb.createQuery(Aluno.class);
```

---

# Root

Representa a entidade principal da consulta.

Exemplo:

```java
Root<Aluno> root =
        query.from(Aluno.class);
```

---

# Exemplo básico

Consulta:

```java
SELECT *
FROM aluno
WHERE nome = 'Iago'
```

Criteria API:

```java
CriteriaBuilder cb =
        entityManager.getCriteriaBuilder();

CriteriaQuery<Aluno> query =
        cb.createQuery(Aluno.class);

Root<Aluno> aluno =
        query.from(Aluno.class);

query.where(
        cb.equal(
            aluno.get("nome"),
            "Iago"
        )
);
```

---

# Adicionando filtros dinamicamente

Exemplo:

```java
List<Predicate> filtros = new ArrayList<>();

if(nome != null){

    filtros.add(
        cb.equal(root.get("nome"), nome)
    );

}

if(ativo != null){

    filtros.add(
        cb.equal(root.get("ativo"), ativo)
    );

}
```

Depois:

```java
query.where(
    filtros.toArray(new Predicate[0])
);
```

Resultado:

A consulta é montada conforme os filtros recebidos.

---

# Criteria API no Spring Boot

Hoje em projetos Spring Boot, normalmente é utilizada através de:

- Specifications.
- Repositories personalizados.
- EntityManager.

O uso mais comum é com:

```text
JpaSpecificationExecutor
```

---

# Relação com Specifications

Specifications são uma abstração criada pelo Spring Data JPA para facilitar o uso da Criteria API.

Exemplo:

```java
Specification<Aluno> filtro =
        (root, query, cb) -> {

    return cb.equal(
        root.get("ativo"),
        true
    );

};
```

O Spring transforma isso em uma consulta Criteria.

---

# Vantagens

- Consultas dinâmicas.
- Evita criar vários métodos diferentes.
- Permite combinar filtros.
- Seguro contra erros de escrita em consultas.

---

# Desvantagens

- Código mais complexo.
- Menos legível que JPQL.
- Pode ficar difícil de manter em consultas grandes.

---

# Quando utilizar?

Use Criteria API quando:

- Existem muitos filtros opcionais.
- A consulta é montada dinamicamente.
- JPQL ficaria com muitas condições.

Exemplo:

```text
Busca avançada

↓

Vários filtros opcionais

↓

Criteria API
```

---

# Erros comuns

- Usar Criteria API para consultas simples.
- Criar consultas muito complexas.
- Misturar muita lógica de negócio na consulta.
- Ignorar Specifications do Spring.

---

# Boas práticas

- Preferir JPQL para consultas fixas.
- Usar Specifications quando possível.
- Manter filtros separados.
- Evitar consultas dinâmicas desnecessárias.

---

# Cola rápida

### Criteria API

Forma programática de criar consultas JPA.

---

### CriteriaBuilder

Cria partes da consulta.

---

### CriteriaQuery

Representa a consulta.

---

### Root

Representa a entidade pesquisada.

---

### Principal uso

Consultas dinâmicas com muitos filtros.

---

# Resumo

Criteria API permite criar consultas JPA utilizando Java.

Fluxo:

```text
Filtros recebidos

↓

Criteria API

↓

Consulta dinâmica

↓

Hibernate gera SQL

↓

Banco de dados
```

Ela é muito útil em sistemas com buscas avançadas, mas para consultas simples o JPQL normalmente é mais recomendado.