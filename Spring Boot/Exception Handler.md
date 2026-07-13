# Exception Handler

**Objetivo:** Aprender a centralizar o tratamento de erros da aplicação e retornar respostas padronizadas para o cliente.

---

# O que é?

Exception Handler é uma forma de tratar exceções de maneira centralizada em uma aplicação Spring Boot.

Ele evita que cada Controller precise tratar erros individualmente.

Sem Exception Handler:

```java
try {

}
catch(Exception e) {

}
```

O código de tratamento ficaria espalhado por vários lugares.

Com Exception Handler:

```text
Controller

↓

Service

↓

Exception

↓

Exception Handler

↓

Resposta padronizada
```

---

# Por que utilizar?

Utilizamos Exception Handler para:

- Centralizar tratamento de erros.
- Padronizar respostas da API.
- Evitar código repetido nos Controllers.
- Melhorar a manutenção da aplicação.

---

# Criando um Exception Handler

Utilizamos a anotação:

```java
@RestControllerAdvice
```

Exemplo:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {


}
```

Ela informa ao Spring que essa classe será responsável por tratar exceções dos Controllers.

---

# Tratando uma exceção específica

Exemplo:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {


    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            ResourceNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }

}
```

Quando essa exceção acontecer, o método será executado automaticamente.

---

# Criando exceções personalizadas

É comum criar exceções próprias para representar erros da aplicação.

Exemplo:

```java
public class ResourceNotFoundException 
        extends RuntimeException {

    public ResourceNotFoundException(String message) {
        super(message);
    }

}
```

Uso no Service:

```java
Aluno aluno = alunoRepository.findById(id)
        .orElseThrow(() ->
            new ResourceNotFoundException(
                    "Aluno não encontrado"
            ));
```

---

# Tratando erros de validação

Quando utilizamos:

```java
@Valid
```

e algum campo é inválido, o Spring lança:

```java
MethodArgumentNotValidException
```

Podemos tratar:

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<?> handleValidation(
        MethodArgumentNotValidException ex) {

    return ResponseEntity
            .badRequest()
            .body("Dados inválidos");
}
```

---

# Criando uma resposta de erro

Em projetos maiores, é comum criar um DTO para erros.

Exemplo:

```java
public record ErrorResponseDto(
        String message,
        LocalDateTime timestamp
) {

}
```

Resposta:

```json
{
    "message": "Aluno não encontrado",
    "timestamp": "2026-07-09T10:30:00"
}
```

---

# Principais exceções tratadas

Exemplos comuns:

```java
ResourceNotFoundException
```

Quando um recurso não existe.

---

```java
MethodArgumentNotValidException
```

Quando a validação do DTO falha.

---

```java
AccessDeniedException
```

Quando o usuário não possui permissão.

---

```java
Exception
```

Erros inesperados da aplicação.

---

# Fluxo de uma exceção

Exemplo:

```text
Controller

↓

Service

↓

Aluno não encontrado

↓

ResourceNotFoundException

↓

Exception Handler

↓

HTTP 404
```

---

# Cola rápida

### @RestControllerAdvice

Centraliza tratamento de exceções dos Controllers.

---

### @ExceptionHandler

Define qual exceção será tratada.

---

### Responsabilidade

↓

Transformar exceções em respostas HTTP padronizadas.

---

### Exception Handler NÃO deve:

- Possuir regras de negócio.
- Acessar Repository.
- Substituir validações do Service.

---

# Quando utilizar?

Utilize Exception Handler para:

- Padronizar erros da API.
- Tratar exceções personalizadas.
- Retornar mensagens claras ao cliente.
- Centralizar respostas de erro.

---

# Erros comuns

- Tratar exceções dentro de todos os Controllers.
- Retornar mensagens diferentes para o mesmo erro.
- Capturar `Exception` para todos os casos.
- Colocar regras de negócio dentro do Handler.

---

# Boas práticas

- Criar exceções específicas para cada situação.
- Utilizar um padrão único de resposta de erro.
- Manter o Handler separado das regras de negócio.
- Retornar códigos HTTP corretos.

---

# Resumo

Exception Handler permite centralizar o tratamento de erros da aplicação.

Fluxo:

```text
Erro

↓

Exception

↓

GlobalExceptionHandler

↓

Resposta HTTP padronizada
```

Em aplicações Spring Boot, ele é essencial para manter Controllers limpos e fornecer respostas consistentes para o cliente.