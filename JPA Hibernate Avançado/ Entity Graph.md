# Entity Graph

**Objetivo:** Entender como o Entity Graph permite controlar quais relacionamentos o Hibernate deve carregar em uma consulta específica.

---

# O que é Entity Graph?

Entity Graph é um recurso do JPA que permite definir quais atributos relacionados devem ser carregados junto com uma entidade.

Ele permite controlar o carregamento de dados sem alterar o `FetchType` da entidade.

Exemplo:

```java
@Entity
public class Aluno {

    @OneToMany(fetch = FetchType.LAZY)
    private List<Avaliacao> avaliacoes;

}
```

Por padrão:

```text
Aluno

↓

Avaliações não carregadas
```

Com Entity Graph:

```text
Aluno

↓

Avaliações carregadas junto
```

---

# Qual problema resolve?

O Entity Graph ajuda principalmente em cenários onde precisamos de alguns relacionamentos, mas não queremos deixar tudo como `EAGER`.

Problema:

```text
Relacionamento LAZY

↓

Precisa dos dados em uma consulta específica

↓

Muitas consultas extras
```

Solução:

```text
Entity Graph

↓

Carrega somente naquele caso
```

---

# Criando um Entity Graph

Exemplo:

```java
@EntityGraph(attributePaths = "avaliacoes")
List<Aluno> findAll();
```

Nesse caso:

```text
Busca Alunos

+

Carrega Avaliações
```

---

# Com mais de um relacionamento

Também podemos carregar múltiplos relacionamentos.

Exemplo:

```java
@EntityGraph(attributePaths = {
        "avaliacoes",
        "turma"
})
List<Aluno> findAll();
```

Resultado:

```text
Aluno

├── Avaliações

└── Turma
```

---

# Entity Graph com método específico

Uma boa prática é criar métodos separados.

Exemplo:

```java
List<Aluno> findAll();
```

Busca normal:

```text
Aluno

↓

Sem relacionamentos extras
```

---

```java
@EntityGraph(attributePaths = "avaliacoes")
List<Aluno> findAllComAvaliacoes();
```

Busca detalhada:

```text
Aluno

↓

Avaliações carregadas
```

---

# Entity Graph x JOIN FETCH

Os dois resolvem problemas parecidos.

## JOIN FETCH

Utiliza JPQL:

```java
@Query("""
SELECT a
FROM Aluno a
JOIN FETCH a.avaliacoes
""")
```

---

## Entity Graph

Utiliza configuração:

```java
@EntityGraph(attributePaths = "avaliacoes")
```

---

Diferença:

| JOIN FETCH | Entity Graph |
|-|-|
| Usa JPQL | Usa anotação |
| Mais controle da consulta | Mais simples |
| Pode ser mais específico | Reutilizável |

---

# Entity Graph em Spring Data JPA

É muito utilizado em Repositories.

Exemplo:

```java
@Repository
public interface AlunoRepository 
        extends JpaRepository<Aluno, Long> {

    @EntityGraph(attributePaths = "avaliacoes")
    Optional<Aluno> findById(Long id);

}
```

Agora quando buscar um aluno:

```java
repository.findById(1L);
```

O relacionamento será carregado junto.

---

# Entity Graph e DTOs

Mesmo utilizando Entity Graph, é importante controlar o retorno da API.

Evite:

```java
return aluno;
```

Prefira:

```java
return alunoMapper.toDto(aluno);
```

Motivo:

- Evita expor entidades.
- Controla dados retornados.
- Evita carregamentos inesperados.

---

# Quando utilizar?

Use Entity Graph quando:

- O relacionamento é normalmente LAZY.
- Apenas algumas consultas precisam dos dados relacionados.
- Quer evitar N+1.
- Quer evitar mudar o FetchType global.

---

# Erros comuns

- Usar Entity Graph em todas as consultas.
- Carregar muitos relacionamentos de uma vez.
- Substituir DTOs pelo Entity Graph.
- Ignorar quantidade de dados retornados.

---

# Boas práticas

- Manter relacionamentos como LAZY.
- Criar Entity Graph apenas quando necessário.
- Usar nomes de métodos claros.
- Combinar com DTOs.
- Avaliar o impacto da consulta gerada.

---

# Cola rápida

### Entity Graph

Define quais relacionamentos serão carregados em uma consulta.

---

### Principal vantagem

Controlar LAZY sem transformar tudo em EAGER.

---

### Uso comum

```java
@EntityGraph(attributePaths = "relacionamento")
```

---

### Resolve

```text
N+1

↓

Menos consultas desnecessárias
```

---

# Resumo

Entity Graph permite escolher quais dados relacionados serão carregados em cada consulta.

Fluxo:

```text
Entidade com LAZY

↓

Consulta específica

↓

Entity Graph define relacionamentos

↓

Hibernate carrega dados necessários
```

É uma ferramenta importante para otimizar consultas JPA/Hibernate sem perder o controle da performance.