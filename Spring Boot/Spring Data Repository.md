# Spring Data Repository

**Objetivo:** Entender como o Spring Data Repository facilita o acesso ao banco de dados através de interfaces e operações prontas de persistência.

---

# O que é?

Repository é a camada responsável pela comunicação entre a aplicação e o banco de dados.

No Spring Boot, utilizamos o Spring Data JPA para criar repositories sem precisar escrever operações básicas de SQL.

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

O Service utiliza o Repository para buscar, salvar, atualizar e remover dados.

---

# Criando um Repository

Um Repository normalmente é uma interface que estende:

```java
JpaRepository
```

Exemplo:

```java
@Repository
public interface AlunoRepository 
        extends JpaRepository<Aluno, Integer> {

}
```

O Spring cria automaticamente a implementação dessa interface.

---

# Principais métodos

Ao utilizar `JpaRepository`, recebemos diversos métodos prontos.

---

## save()

Salva ou atualiza uma entidade.

Exemplo:

```java
alunoRepository.save(aluno);
```

---

## findById()

Busca um registro pelo seu identificador.

Exemplo:

```java
Optional<Aluno> aluno =
        alunoRepository.findById(id);
```

---

## findAll()

Retorna todos os registros.

Exemplo:

```java
List<Aluno> alunos =
        alunoRepository.findAll();
```

---

## deleteById()

Remove um registro pelo ID.

Exemplo:

```java
alunoRepository.deleteById(id);
```

---

## existsById()

Verifica se um registro existe.

Exemplo:

```java
boolean existe =
        alunoRepository.existsById(id);
```

---

# Comunicação com o Service

O Repository não deve ser chamado diretamente pelo Controller.

Fluxo correto:

```text
Controller

↓

Service

↓

Repository
```

Exemplo:

```java
@Service
@RequiredArgsConstructor
public class AlunoService {

    private final AlunoRepository alunoRepository;


    public Aluno findById(Integer id) {

        return alunoRepository.findById(id)
                .orElseThrow();

    }

}
```

---

# Criando consultas personalizadas

O Spring Data permite criar métodos personalizados pelo nome do método.

Exemplo:

```java
Optional<Aluno> findByEmail(String email);
```

O Spring entende:

```text
Buscar Aluno

onde

email = valor informado
```

---

# Query Method

Exemplos:

Buscar por nome:

```java
List<Aluno> findByNome(String nome);
```

Buscar contendo texto:

```java
List<Aluno> findByNomeContaining(String nome);
```

Buscar ignorando maiúsculas e minúsculas:

```java
Optional<Aluno> findByEmailIgnoreCase(String email);
```

---

# JpaRepository x Repository

## Repository

Interface básica do Spring Data.

Possui apenas operações essenciais.

---

## JpaRepository

Mais utilizada em aplicações Spring Boot.

Possui:

- CRUD completo.
- Paginação.
- Ordenação.
- Métodos de persistência.

---

# Cola rápida

### Repository

Camada responsável pelo acesso aos dados.

---

### JpaRepository

Interface que fornece operações prontas de banco.

---

### Principais métodos:

```java
save()

findById()

findAll()

deleteById()

existsById()
```

---

### Responsabilidade

↓

Comunicar com o banco de dados.

---

### Repository NÃO deve:

- Possuir regras de negócio.
- Ser chamado diretamente pelo Controller.
- Fazer validações da aplicação.

---

# Quando utilizar?

Utilize Repository para:

- Buscar dados.
- Salvar entidades.
- Atualizar registros.
- Remover informações.
- Criar consultas personalizadas.

---

# Erros comuns

- Colocar regras de negócio no Repository.
- Acessar Repository diretamente pelo Controller.
- Criar SQL desnecessário para operações simples.
- Criar métodos gigantes de consulta.

---

# Boas práticas

- Manter Repository apenas com acesso aos dados.
- Utilizar Service para regras de negócio.
- Utilizar nomes claros nos métodos personalizados.
- Preferir métodos do Spring Data antes de criar consultas manuais.

---

# Resumo

Spring Data Repository simplifica o acesso ao banco de dados através de interfaces prontas.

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

Com `JpaRepository`, a aplicação recebe operações CRUD, paginação e consultas personalizadas sem precisar implementar código repetitivo.