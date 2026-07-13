# Tratamento de Exceções

**Objetivo:** Entender como tratar erros de forma organizada em uma aplicação e por que as exceções devem ser centralizadas para manter Controllers e Services limpos.

---

# O que é?

Tratamento de exceções é o processo de controlar situações inesperadas ou inválidas durante a execução da aplicação.

Exemplos:

- Usuário não encontrado.
- Email já cadastrado.
- Dados inválidos.
- Acesso não permitido.
- Erros internos.

---

# Por que utilizar?

Sem um tratamento adequado, cada camada da aplicação começa a tratar erros de forma diferente.

Exemplo ruim:

```java
@GetMapping("/{id}")
public ResponseEntity<?> findById(
        @PathVariable Integer id){

    try {

        return ResponseEntity.ok(
                service.findById(id)
        );

    } catch(Exception e){

        return ResponseEntity
                .status(500)
                .body("Erro");

    }

}
```

Problemas:

- Código repetido.
- Controllers ficam grandes.
- Respostas inconsistentes.
- Difícil manutenção.

---

# Exceções personalizadas

Uma boa prática é criar exceções específicas para cada situação.

Exemplo:

```java
public class ResourceNotFoundException
        extends RuntimeException {


    public ResourceNotFoundException(
            String message){

        super(message);

    }

}
```

Agora a aplicação possui uma exceção clara:

```text
Recurso não encontrado
```

---

# Lançando exceções no Service

As regras de negócio devem lançar as exceções.

Exemplo:

```java
public AlunoResponseDto findById(
        Integer id){

    Aluno aluno =
            repository.findById(id)
            .orElseThrow(() ->
                new ResourceNotFoundException(
                    "Aluno não encontrado"
                ));

    return mapper.toDto(aluno);

}
```

O Service informa que algo inválido aconteceu.

---

# @ControllerAdvice

O Spring permite centralizar o tratamento de erros utilizando:

```java
@ControllerAdvice
```

Ele intercepta exceções lançadas pelos Controllers e Services.

Exemplo:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {


}
```

---

# @ExceptionHandler

Define qual exceção será tratada.

Exemplo:

```java
@ExceptionHandler(
        ResourceNotFoundException.class)
public ResponseEntity<?> handleNotFound(
        ResourceNotFoundException ex){

    return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());

}
```

---

# Fluxo do tratamento

```text
Controller

↓

Service executa regra

↓

Exceção lançada

↓

GlobalExceptionHandler captura

↓

Resposta HTTP retornada
```

---

# Criando respostas de erro

Uma API normalmente retorna um padrão de erro.

Exemplo:

```json
{
    "timestamp": "2026-07-09T10:00:00",
    "status": 404,
    "error": "Not Found",
    "message": "Aluno não encontrado",
    "path": "/alunos/10"
}
```

---

# Códigos HTTP comuns

## 400 Bad Request

Dados enviados são inválidos.

Exemplo:

```text
Email em formato incorreto
```

---

## 401 Unauthorized

Usuário não autenticado.

Exemplo:

```text
JWT ausente ou inválido
```

---

## 403 Forbidden

Usuário autenticado, mas sem permissão.

Exemplo:

```text
USER tentando acessar ADMIN
```

---

## 404 Not Found

Recurso não encontrado.

Exemplo:

```text
Aluno inexistente
```

---

## 500 Internal Server Error

Erro inesperado no servidor.

---

# Bean Validation e exceções

Erros de validação também podem ser tratados.

Exemplo:

```java
@NotBlank
private String nome;
```

Caso o usuário envie:

```json
{
    "nome": ""
}
```

A aplicação retorna:

```text
400 Bad Request
```

---

# Exceções e arquitetura

Cada camada possui sua responsabilidade:

## Controller

Recebe requisição.

---

## Service

Identifica regras inválidas e lança exceções.

---

## Exception Handler

Transforma exceção em resposta HTTP.

---

# Cola rápida

### Exception

Representa uma situação de erro.

---

### RuntimeException

Base comum para exceções de negócio.

---

### @RestControllerAdvice

Centraliza tratamento de erros.

---

### @ExceptionHandler

Define como tratar uma exceção específica.

---

# Quando utilizar?

Utilize tratamento de exceções quando:

- A aplicação possui regras de negócio.
- Existem diferentes erros possíveis.
- É necessário padronizar respostas.
- A API será consumida por outros sistemas.

---

# Erros comuns

- Usar try/catch em todos Controllers.
- Retornar mensagens genéricas para todos erros.
- Expor stack trace para o cliente.
- Criar uma única exceção para tudo.
- Misturar tratamento de erro com regra de negócio.

---

# Boas práticas

- Criar exceções específicas.
- Centralizar tratamento com `@RestControllerAdvice`.
- Retornar códigos HTTP corretos.
- Criar respostas de erro padronizadas.
- Não expor detalhes internos da aplicação.

---

# Resumo

O tratamento de exceções organiza a forma como a aplicação reage aos erros.

Fluxo:

```text
Regra inválida

↓

Service lança exceção

↓

GlobalExceptionHandler captura

↓

Resposta HTTP padronizada
```

Uma aplicação bem estruturada utiliza exceções para manter o código limpo, previsível e fácil de manter.