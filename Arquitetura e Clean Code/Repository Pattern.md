# Repository Pattern

**Objetivo:** Entender o papel do Repository Pattern na arquitetura e como ele separa a lógica de acesso aos dados das regras de negócio da aplicação.

---

# O que é?

Repository Pattern é um padrão de projeto utilizado para abstrair o acesso aos dados.

Ele cria uma camada responsável pela comunicação com a fonte de dados, como:

- Banco de dados.
- APIs externas.
- Arquivos.
- Outros sistemas.

A aplicação trabalha com uma abstração, sem precisar conhecer detalhes de como os dados são armazenados.

Fluxo:

```text
Service

↓

Repository

↓

Banco de Dados
```

---

# Por que utilizar?

Sem Repository, a lógica de negócio ficaria misturada com código de persistência.

Exemplo ruim:

```java
public class AlunoService {


    public Aluno buscarAluno(Integer id){

        Connection connection =
                DriverManager.getConnection(...);

        // SQL

        // Executa consulta

        // Monta objeto

    }

}
```

Problemas:

- Service conhece detalhes do banco.
- Código difícil de testar.
- Alto acoplamento.
- Difícil trocar tecnologia de armazenamento.

---

# Com Repository

O Service apenas solicita os dados:

```java
Aluno aluno =
        alunoRepository.findById(id)
        .orElseThrow();
```

O Service não sabe:

- Qual banco é utilizado.
- Como a consulta é executada.
- Como os dados são recuperados.

---

# Repository no Spring Boot

O Spring Data JPA facilita a criação de Repositories.

Exemplo:

```java
@Repository
public interface AlunoRepository
        extends JpaRepository<Aluno, Integer> {


}
```

O Spring gera automaticamente a implementação.

---

# Responsabilidade do Repository

O Repository deve cuidar de:

- Buscar dados.
- Salvar registros.
- Atualizar informações.
- Excluir dados.
- Criar consultas.

Exemplos:

```java
save()
```

```java
findById()
```

```java
findAll()
```

```java
deleteById()
```

---

# O que NÃO deve ficar no Repository?

O Repository não deve possuir:

- Regras de negócio.
- Validações de aplicação.
- Controle de permissões.
- Lógica de autenticação.

Exemplo incorreto:

```java
public void salvarAluno(Aluno aluno){

    if(aluno.getIdade() < 18){

        throw new Exception();

    }

    save(aluno);

}
```

Essa validação pertence ao Service.

---

# Repository x Service

Cada camada possui uma responsabilidade:

## Repository

```text
Como buscar ou salvar dados?
```

---

## Service

```text
O que deve acontecer com esses dados?
```

---

Exemplo:

Cadastrar aluno:

```text
Controller

↓

Service

↓

Verifica regras

↓

Repository.save()

↓

Banco
```

---

# JpaRepository

O Spring Data JPA fornece métodos prontos.

Exemplo:

```java
public interface AlunoRepository
        extends JpaRepository<Aluno, Long> {

}
```

Métodos disponíveis:

```java
save()
```

Salva ou atualiza.

---

```java
findById()
```

Busca por ID.

---

```java
findAll()
```

Busca todos registros.

---

```java
delete()
```

Remove registro.

---

# Consultas personalizadas

Quando métodos prontos não são suficientes, podemos criar consultas.

Exemplo:

```java
Optional<Aluno> findByEmail(
        String email);
```

O Spring gera a consulta automaticamente.

---

# Repository na arquitetura

Fluxo completo:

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

Retorno:

```text
Banco

↓

Entity

↓

Repository

↓

Service

↓

Controller
```

---

# Repository Pattern e testes

A separação facilita testes.

Exemplo:

```text
AlunoService

↓

AlunoRepository (Mock)

```

O Service pode ser testado sem banco real.

---

# Cola rápida

### Repository

Camada responsável pelo acesso aos dados.

---

### Responsabilidade

↓

Persistência.

---

### Repository pode acessar:

- Banco de dados.
- JPA.
- Queries.

---

### Repository NÃO deve:

- Possuir regras de negócio.
- Validar dados da aplicação.
- Controlar permissões.

---

# Quando utilizar?

Utilize Repository quando:

- Existe persistência de dados.
- A aplicação possui banco de dados.
- É necessário separar negócio de armazenamento.

---

# Erros comuns

- Fazer consultas diretamente no Service.
- Colocar regras de negócio no Repository.
- Criar métodos gigantes de consulta.
- Usar Repository como camada de negócio.

---

# Boas práticas

- Manter Repository focado em persistência.
- Criar métodos com nomes claros.
- Utilizar interfaces quando possível.
- Deixar regras de negócio no Service.
- Criar consultas específicas apenas quando necessário.

---

# Resumo

Repository Pattern cria uma camada de abstração para acesso aos dados.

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

O Repository conhece a persistência, enquanto o Service conhece as regras de negócio.

Essa separação reduz acoplamento e torna a aplicação mais organizada, testável e fácil de evoluir.