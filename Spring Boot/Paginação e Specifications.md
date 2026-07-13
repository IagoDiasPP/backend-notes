# Paginação e Specifications

**Objetivo:** Entender como implementar consultas mais eficientes utilizando paginação e filtros dinâmicos com Spring Data JPA.

---

# O que é Paginação?

Paginação é uma técnica utilizada para dividir grandes quantidades de dados em pequenas partes.

Em vez de retornar todos os registros de uma vez, a API retorna apenas uma página com uma quantidade limitada de resultados.

Exemplo:

Sem paginação:

```text
Banco

↓

10.000 registros

↓

API retorna tudo
```

Com paginação:

```text
Banco

↓

10.000 registros

↓

Página 1 → 20 registros

Página 2 → 20 registros

Página 3 → 20 registros
```

---

# Por que utilizar?

A paginação ajuda a:

- Melhorar desempenho.
- Reduzir uso de memória.
- Evitar respostas muito grandes.
- Melhorar experiência do usuário.

---

# Pageable

O Spring Data JPA utiliza a interface:

```java
Pageable
```

para receber informações da página desejada.

Exemplo:

```java
@GetMapping
public Page<Aluno> findAll(Pageable pageable) {

    return alunoRepository.findAll(pageable);

}
```

---

# Page

O retorno da paginação utiliza:

```java
Page<T>
```

Ele contém:

- Dados da página atual.
- Quantidade total de registros.
- Quantidade de páginas.
- Informações de navegação.

Exemplo de resposta:

```json
{
    "content": [
        {
            "id": 1,
            "nome": "João"
        }
    ],
    "totalElements": 100,
    "totalPages": 5
}
```

---

# Utilizando parâmetros na URL

Exemplo:

```http
GET /alunos?page=0&size=10
```

Onde:

```text
page

↓

Número da página


size

↓

Quantidade de registros por página
```

---

# Ordenação

Também é possível ordenar resultados.

Exemplo:

```http
GET /alunos?page=0&size=10&sort=nome,asc
```

Resultado:

```text
Alunos ordenados pelo nome em ordem crescente
```

---

# Implementação no Repository

O Repository já possui suporte à paginação.

Exemplo:

```java
@Repository
public interface AlunoRepository 
        extends JpaRepository<Aluno, Integer> {

}
```

Método utilizado:

```java
Page<Aluno> findAll(Pageable pageable);
```

---

# Paginação no Service

Exemplo:

```java
public Page<AlunoResponseDto> findAll(
        Pageable pageable) {

    return alunoRepository.findAll(pageable)
            .map(aluno -> 
                new AlunoResponseDto(
                    aluno.getId(),
                    aluno.getNome(),
                    aluno.getEmail()
                )
            );
}
```

---

# O que são Specifications?

Specifications permitem criar filtros dinâmicos utilizando Criteria API.

São utilizadas quando a aplicação possui muitas possibilidades de busca.

Exemplo:

Pesquisar alunos por:

- Nome.
- Email.
- Idade.
- Data de cadastro.

Sem Specifications:

```text
findByNomeAndEmailAndIdadeAndData(...)
```

A quantidade de métodos pode crescer muito.

Com Specifications:

```text
Filtros combinados dinamicamente
```

---

# Criando uma Specification

Exemplo:

```java
public class AlunoSpecification {


    public static Specification<Aluno> 
            nomeContem(String nome) {

        return (root, query, cb) ->
                cb.like(
                    root.get("nome"),
                    "%" + nome + "%"
                );
    }

}
```

---

# Utilizando Specification no Repository

O Repository precisa implementar:

```java
JpaSpecificationExecutor
```

Exemplo:

```java
public interface AlunoRepository
        extends JpaRepository<Aluno, Integer>,
                JpaSpecificationExecutor<Aluno> {

}
```

Agora podemos utilizar:

```java
alunoRepository.findAll(
        specification,
        pageable
);
```

---

# Paginação + Specifications

É comum utilizar os dois juntos.

Fluxo:

```text
Controller

↓

Filtros recebidos

↓

Specification cria a consulta

↓

Repository executa

↓

Page retorna os dados
```

Exemplo:

```java
Page<Aluno> alunos =
        alunoRepository.findAll(
                specification,
                pageable
        );
```

---

# Cola rápida

### Paginação

Divide grandes resultados em páginas menores.

---

### Pageable

Define:

```text
Página

Quantidade

Ordenação
```

---

### Page

Retorna:

```text
Dados

Total de registros

Total de páginas
```

---

### Specifications

Criam filtros dinâmicos no banco.

---

### JpaSpecificationExecutor

Permite utilizar Specifications no Repository.

---

# Quando utilizar?

Utilize paginação quando:

- Existem muitos registros.
- A API retorna listas grandes.
- É necessário controlar quantidade de dados.

Utilize Specifications quando:

- Existem muitos filtros opcionais.
- Consultas precisam ser dinâmicas.
- Criar vários métodos no Repository ficaria inviável.

---

# Erros comuns

- Retornar listas enormes sem paginação.
- Criar muitos métodos `findBy` para filtros diferentes.
- Colocar lógica de filtro no Controller.
- Esquecer de adicionar `JpaSpecificationExecutor`.

---

# Boas práticas

- Utilizar paginação em endpoints de listagem.
- Definir limites de tamanho de página.
- Manter Specifications separadas do Repository.
- Combinar Specifications apenas quando necessário.

---

# Resumo

Paginação e Specifications ajudam a criar consultas mais eficientes e flexíveis.

Fluxo:

```text
Controller

↓

Service

↓

Repository

↓

Banco de Dados
```

Paginação controla a quantidade de dados retornados.

Specifications permitem criar filtros dinâmicos sem criar vários métodos diferentes no Repository.