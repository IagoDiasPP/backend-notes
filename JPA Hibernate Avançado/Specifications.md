# Specifications

**Objetivo:** Entender como funcionam as Specifications no Spring Data JPA e como criar consultas dinâmicas utilizando filtros reutilizáveis.

---

# O que são Specifications?

Specifications são uma forma do Spring Data JPA criar consultas dinâmicas utilizando a Criteria API internamente.

Elas permitem montar filtros conforme os parâmetros recebidos pela aplicação.

Exemplo:

```text
Usuário busca alunos

↓

Informa nome

↓

Informa idade

↓

Informa status

↓

Consulta é montada dinamicamente
```

---

# Por que utilizar?

Imagine uma busca com vários filtros:

```text
GET /alunos?

nome=Iago

idade=24

ativo=true
```

Sem Specifications, poderíamos precisar criar vários métodos:

```java
findByNome()

findByNomeAndIdade()

findByNomeAndStatus()

findByIdadeAndStatus()
```

Com Specifications:

```text
Um filtro dinâmico

↓

Combina somente as condições necessárias
```

---

# Habilitando no Repository

O Repository precisa implementar:

```java
JpaSpecificationExecutor
```

Exemplo:

```java
public interface AlunoRepository
        extends JpaRepository<Aluno, Long>,
        JpaSpecificationExecutor<Aluno> {

}
```

Agora o Repository suporta Specifications.

---

# Criando uma Specification

Exemplo:

```java
public class AlunoSpecification {

    public static Specification<Aluno> nomeIgual(String nome){

        return (root, query, cb) ->
                cb.equal(
                    root.get("nome"),
                    nome
                );
    }

}
```

Essa Specification gera:

```sql
WHERE nome = ?
```

---

# Utilizando a Specification

Exemplo:

```java
repository.findAll(
    AlunoSpecification.nomeIgual("Iago")
);
```

Fluxo:

```text
Specification

↓

Criteria API

↓

Hibernate

↓

SQL
```

---

# Combinando filtros

Specifications podem ser combinadas.

Exemplo:

```java
Specification<Aluno> filtro =
        nomeIgual("Iago")
        .and(ativo(true));
```

Resultado:

```text
WHERE nome = 'Iago'

AND ativo = true
```

---

# OR

Também é possível utilizar:

```java
.or()
```

Exemplo:

```java
nomeIgual("Iago")
.or(nomeIgual("Maria"))
```

Resultado:

```text
WHERE nome = 'Iago'

OR nome = 'Maria'
```

---

# Exemplo em uma API

Filtros recebidos:

```java
public record AlunoFiltro(
        String nome,
        Boolean ativo
){}
```

A aplicação cria:

```text
Filtro possui nome

↓

Adiciona condição


Filtro possui ativo

↓

Adiciona condição
```

No final:

```java
repository.findAll(specification);
```

---

# Specifications e DTOs

É comum utilizar DTOs para receber filtros.

Exemplo:

```java
GET /alunos

{
 "nome": "Iago",
 "ativo": true
}
```

O Service transforma:

```text
DTO de filtro

↓

Specification

↓

Consulta
```

---

# Specifications x JPQL

| JPQL | Specifications |
|-|-|
| Consulta fixa | Consulta dinâmica |
| Mais simples | Mais flexível |
| Melhor leitura | Melhor para muitos filtros |

---

# Quando utilizar?

Use Specifications quando:

- Existem muitos filtros opcionais.
- A busca muda conforme parâmetros.
- Precisa combinar várias condições.

Exemplo:

```text
Tela de pesquisa avançada

↓

Specifications
```

---

# Erros comuns

- Usar Specification para consultas simples.
- Colocar regras de negócio dentro do filtro.
- Criar Specifications gigantes.
- Ignorar métodos simples do Spring Data.

---

# Boas práticas

- Criar Specifications pequenas e reutilizáveis.
- Separar cada filtro em um método.
- Usar DTOs para receber filtros.
- Manter regras de negócio no Service.
- Utilizar Specifications apenas para consultas.

---

# Cola rápida

### Specification

Filtro dinâmico usando Criteria API.

---

### JpaSpecificationExecutor

Habilita consultas com Specifications.

---

### and()

Combina filtros obrigatórios.

---

### or()

Combina alternativas.

---

# Resumo

Specifications facilitam a criação de consultas dinâmicas no Spring Data JPA.

Fluxo:

```text
Filtros recebidos

↓

Specifications

↓

Criteria API

↓

Hibernate

↓

Banco de dados
```

São muito utilizadas em APIs que possuem telas de pesquisa avançada e muitos filtros opcionais.