# MVC

**Objetivo:** Entender o padrão arquitetural MVC e como ele organiza as responsabilidades dentro de uma aplicação.

---

# O que é?

MVC (Model-View-Controller) é um padrão de arquitetura utilizado para separar responsabilidades dentro de uma aplicação.

Ele divide o sistema em três partes principais:

```text
Model

View

Controller
```

Cada camada possui uma responsabilidade específica.

---

# Estrutura do MVC

```text
        Cliente

           ↓

      Controller

           ↓

        Model

           ↓

       Banco de Dados
```

---

# Model

O Model representa os dados e as regras relacionadas ao domínio da aplicação.

Ele normalmente contém:

- Entidades.
- Objetos de negócio.
- Estruturas de dados.

Exemplo:

```java
@Entity
public class Aluno {

    private Integer id;

    private String nome;

    private String email;

}
```

O Model representa a informação que a aplicação trabalha.

---

# View

A View é responsável pela apresentação das informações ao usuário.

Exemplos:

- HTML.
- Templates.
- Interfaces gráficas.
- Respostas formatadas.

Em APIs REST, a View normalmente é substituída pelo formato JSON retornado pela aplicação.

Exemplo:

```json
{
    "id": 1,
    "nome": "João"
}
```

---

# Controller

O Controller é responsável por receber as requisições e direcionar o fluxo da aplicação.

Responsabilidades:

- Receber dados da requisição.
- Validar entrada básica.
- Chamar serviços.
- Retornar respostas.

Exemplo:

```java
@RestController
@RequestMapping("/alunos")
public class AlunoController {


    @GetMapping("/{id}")
    public ResponseEntity<?> findById(
            @PathVariable Integer id){

        return ResponseEntity.ok(
                service.findById(id)
        );
    }

}
```

---

# MVC no Spring Boot

Em aplicações Spring Boot, normalmente temos:

```text
Controller

↓

Service

↓

Repository

↓

Database
```

O Spring adiciona a camada Service para separar regras de negócio.

---

# Responsabilidade das camadas

## Controller

Responsável por:

- HTTP.
- Entrada e saída de dados.
- Status codes.

Não deve:

- Possuir regra de negócio.
- Fazer consultas diretamente no banco.

---

## Service

Responsável por:

- Regras de negócio.
- Validações.
- Orquestração de operações.

---

## Repository

Responsável por:

- Comunicação com banco.
- Persistência.
- Consultas.

---

## Model

Responsável por:

- Representar entidades e dados do domínio.

---

# Exemplo de fluxo

Buscar um aluno:

```text
Cliente

↓

Controller recebe ID

↓

Service aplica regras

↓

Repository busca no banco

↓

Model retornado

↓

Resposta JSON
```

---

# Cola rápida

### MVC

Padrão para separar responsabilidades.

---

### Model

Representa dados e domínio.

---

### View

Responsável pela apresentação.

---

### Controller

Recebe requisições e controla o fluxo.

---

### Spring Boot

Normalmente utiliza:

```text
Controller

↓

Service

↓

Repository

↓

Banco
```

---

# Quando utilizar?

Utilize MVC quando:

- A aplicação precisa de organização.
- Existem diferentes responsabilidades.
- O projeto precisa crescer sem virar código difícil de manter.

---

# Erros comuns

- Colocar regra de negócio no Controller.
- Acessar banco diretamente no Controller.
- Criar entidades gigantes com muitas responsabilidades.
- Misturar apresentação com lógica de negócio.

---

# Boas práticas

- Manter cada camada com uma responsabilidade.
- Utilizar Services para regras de negócio.
- Utilizar Repository apenas para persistência.
- Evitar acoplamento entre camadas.

---

# Resumo

MVC organiza uma aplicação separando responsabilidades.

Fluxo:

```text
Controller

↓

Service

↓

Repository

↓

Model

↓

Banco de Dados
```

Essa separação torna o código mais organizado, testável e fácil de evoluir.