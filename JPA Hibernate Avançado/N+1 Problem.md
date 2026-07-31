# N+1 Problem

**Objetivo:** Entender o problema N+1 no JPA/Hibernate, por que ele acontece e como evitar consultas desnecessárias ao banco de dados.

---

# O que é o problema N+1?

O problema N+1 acontece quando o Hibernate executa várias consultas ao banco quando poderia executar apenas uma.

Normalmente ocorre ao buscar uma lista de entidades que possuem relacionamentos.

Exemplo:

```java
List<Aluno> alunos = alunoRepository.findAll();
```

Depois:

```java
alunos.forEach(aluno -> {

    aluno.getAvaliacoes();

});
```

---

# Como acontece?

Imagine que existem 10 alunos.

Primeira consulta:

```sql
SELECT * FROM aluno;
```

Resultado:

```text
10 alunos encontrados
```

Depois, ao acessar as avaliações:

```sql
SELECT * FROM avaliacao WHERE aluno_id = 1;

SELECT * FROM avaliacao WHERE aluno_id = 2;

SELECT * FROM avaliacao WHERE aluno_id = 3;

...

SELECT * FROM avaliacao WHERE aluno_id = 10;
```

Resultado:

```text
1 consulta inicial

+

10 consultas adicionais

=

11 consultas
```

Por isso o nome:

```text
N + 1

N = quantidade de registros

1 = consulta inicial
```

---

# Por que acontece?

O principal motivo é o carregamento LAZY.

Exemplo:

```java
@OneToMany(fetch = FetchType.LAZY)
private List<Avaliacao> avaliacoes;
```

O Hibernate busca os dados somente quando o relacionamento é acessado.

Fluxo:

```text
Busca alunos

↓

Somente alunos carregados

↓

Acessa avaliações

↓

Hibernate faz novas consultas
```

---

# Impacto na aplicação

Em poucos registros o problema pode passar despercebido.

Mas em sistemas grandes pode causar:

- Muitas consultas ao banco.
- Maior tempo de resposta.
- Sobrecarga no banco.
- Lentidão na API.

---

# Como identificar?

Uma forma comum é analisar os logs do Hibernate.

Exemplo:

```text
Hibernate:

select
    aluno
from
    aluno

Hibernate:

select
    avaliacao
from
    avaliacao
where
    aluno_id=?
```

Se aparecerem várias consultas iguais mudando apenas o ID, pode existir N+1.

---

# Solução 1 - JOIN FETCH

O JOIN FETCH busca a entidade e o relacionamento em uma única consulta.

Exemplo:

```java
@Query("""
    SELECT a
    FROM Aluno a
    JOIN FETCH a.avaliacoes
""")
List<Aluno> buscarComAvaliacoes();
```

SQL aproximado:

```sql
SELECT *
FROM aluno
JOIN avaliacao
ON aluno.id = avaliacao.aluno_id;
```

Resultado:

```text
1 consulta

↓

Aluno + Avaliações
```

---

# Solução 2 - EntityGraph

O EntityGraph permite informar ao Spring quais relacionamentos devem ser carregados.

Exemplo:

```java
@EntityGraph(attributePaths = "avaliacoes")
List<Aluno> findAll();
```

Fluxo:

```text
Busca Aluno

↓

Carrega Avaliacoes junto
```

---

# Solução 3 - DTO Projection

Outra abordagem é buscar somente os dados necessários.

Exemplo:

```java
public record AlunoResponse(
        Long id,
        String nome
) {}
```

Consulta:

```java
SELECT new AlunoResponse(
    a.id,
    a.nome
)
FROM Aluno a
```

Vantagem:

- Menos dados carregados.
- Melhor controle da resposta.

---

# N+1 e FetchType EAGER

Mudar tudo para EAGER geralmente não é uma solução.

Exemplo:

```java
@OneToMany(fetch = FetchType.EAGER)
```

Pode causar:

- Carregamento excessivo.
- Consultas grandes.
- Problemas de performance.

O ideal é controlar quais dados precisam ser buscados.

---

# Em aplicações Spring Boot

Um cenário comum:

```text
Controller

↓

Service

↓

Repository.findAll()

↓

Retorna entidades

↓

Acessa relacionamentos

↓

N+1 acontece
```

A solução normalmente fica no Repository ou Service.

---

# Cola rápida

### N+1

Muitas consultas geradas para buscar relacionamentos.

---

### Causa comum

LAZY + acesso a relacionamentos em loop.

---

### Soluções

```text
JOIN FETCH

EntityGraph

DTO Projection
```

---

### Evitar

Trocar tudo para EAGER.

---

# Quando se preocupar?

Preste atenção quando:

- Buscar listas grandes.
- Usar relacionamentos JPA.
- A API estiver lenta.
- Existirem muitas consultas repetidas.

---

# Erros comuns

- Usar `findAll()` sem analisar relacionamentos.
- Retornar entidades diretamente.
- Resolver tudo com EAGER.
- Ignorar logs SQL do Hibernate.

---

# Boas práticas

- Utilizar DTOs nas respostas.
- Buscar somente os dados necessários.
- Monitorar consultas geradas pelo Hibernate.
- Usar JOIN FETCH ou EntityGraph quando necessário.
- Avaliar performance antes de otimizar.

---

# Resumo

O problema N+1 acontece quando o Hibernate realiza consultas extras para carregar relacionamentos.

Fluxo problemático:

```text
Buscar lista

↓

N registros encontrados

↓

N novas consultas

↓

Performance prejudicada
```

A solução é controlar o carregamento dos dados utilizando recursos como:

```text
JOIN FETCH

EntityGraph

DTO Projection
```

Entender N+1 é essencial para construir APIs Spring Boot eficientes com JPA/Hibernate.