# Service Layer

**Objetivo:** Entender o papel da camada Service na arquitetura e por que ela concentra as regras de negócio da aplicação.

---

# O que é?

Service Layer é uma camada responsável por centralizar a lógica de negócio da aplicação.

Ela fica entre o Controller e o Repository, funcionando como uma ponte entre a entrada da API e a persistência dos dados.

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

---

# Por que utilizar?

Sem uma camada Service, o Controller acaba acumulando responsabilidades.

Exemplo ruim:

```java
@PostMapping
public ResponseEntity<?> create(
        @RequestBody AlunoDto dto) {


    if(repository.existsByEmail(dto.email())){

        throw new Exception();

    }


    Aluno aluno = new Aluno();

    aluno.setNome(dto.nome());

    repository.save(aluno);


    return ResponseEntity.ok(aluno);

}
```

Problemas:

- Controller possui regra de negócio.
- Difícil manutenção.
- Difícil testar.
- Código fica acoplado ao HTTP.

---

# Com Service

O Controller apenas delega:

```java
@PostMapping
public ResponseEntity<?> create(
        @RequestBody AlunoDto dto) {

    return ResponseEntity.ok(
            alunoService.create(dto)
    );

}
```

A lógica fica no Service:

```java
@Service
public class AlunoService {


    public AlunoResponseDto create(
            AlunoCreateDto dto){

        // regras de negócio

        // salvar dados

        return response;

    }

}
```

---

# Responsabilidades do Service

O Service deve cuidar de:

- Regras de negócio.
- Validações da aplicação.
- Orquestração de operações.
- Comunicação entre Repositories.
- Conversão de dados quando necessário.
- Chamada de serviços externos.

---

# Exemplos de regras de negócio

Verificar se email já existe:

```java
if(repository.existsByEmail(email)){

    throw new EmailAlreadyExistsException();

}
```

---

Validar disponibilidade:

```java
if(produto.getEstoque() <= 0){

    throw new EstoqueException();

}
```

---

Controlar operações:

```text
Criar pedido

↓

Verificar usuário

↓

Verificar produtos

↓

Calcular valor

↓

Salvar pedido
```

---

# O que NÃO deve ficar no Service?

O Service não deve:

- Receber requisições HTTP.
- Conhecer URLs.
- Retornar ResponseEntity.
- Manipular diretamente objetos HTTP.

Exemplo incorreto:

```java
public ResponseEntity<?> buscarAluno(){

}
```

Isso pertence ao Controller.

---

# Service e Repository

O Service utiliza Repository para acessar dados.

Exemplo:

```java
Aluno aluno =
        alunoRepository.findById(id)
        .orElseThrow();
```

Fluxo:

```text
Service

↓

Solicita dados

↓

Repository

↓

Banco
```

---

# Service e DTO

O Service pode trabalhar com DTOs para controlar entrada e saída.

Exemplo:

```java
public AlunoResponseDto findById(
        Integer id){

    Aluno aluno =
            repository.findById(id)
            .orElseThrow();


    return mapper.toDto(aluno);

}
```

---

# Service e SOLID

A Service Layer aplica vários princípios SOLID.

## Single Responsibility

Cada Service possui uma responsabilidade.

Exemplo:

```text
AlunoService

↓

Regras relacionadas a alunos
```

---

## Dependency Inversion

Dependências são injetadas:

```java
private final AlunoRepository repository;
```

Ao invés de:

```java
new AlunoRepository();
```

---

# Service na arquitetura

Fluxo completo:

```text
Cliente

↓

Controller

↓

DTO

↓

Service

↓

Mapper

↓

Entity

↓

Repository

↓

Banco
```

---

# Testes com Service

A camada Service é uma das principais para testes unitários.

Exemplo:

```text
AlunoService

↓

AlunoRepository (Mock)
```

O banco não é necessário.

Utilizamos:

- Mockito.
- JUnit.

---

# Cola rápida

### Service Layer

Camada das regras de negócio.

---

### Responsabilidade

↓

Decidir o que a aplicação deve fazer.

---

### Service pode acessar:

- Repository.
- Mapper.
- Outros Services.
- APIs externas.

---

### Service NÃO deve:

- Controlar HTTP.
- Retornar ResponseEntity.
- Fazer SQL diretamente.

---

# Quando utilizar?

Utilize Service quando:

- A aplicação possui regras de negócio.
- Existem múltiplas operações.
- O projeto precisa crescer.
- É necessário testar lógica isoladamente.

---

# Erros comuns

- Colocar tudo no Controller.
- Criar Services gigantes.
- Misturar persistência com regras de negócio.
- Criar métodos sem responsabilidade clara.
- Fazer chamadas desnecessárias entre Services.

---

# Boas práticas

- Manter Services com responsabilidades bem definidas.
- Criar métodos pequenos.
- Centralizar regras de negócio.
- Utilizar injeção de dependência.
- Testar regras importantes.

---

# Resumo

A Service Layer é responsável por concentrar a lógica de negócio da aplicação.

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

Ela mantém Controllers simples, facilita testes e organiza o crescimento da aplicação.