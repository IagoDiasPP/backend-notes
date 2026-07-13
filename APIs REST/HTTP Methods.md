# HTTP Methods

**Objetivo:** Entender os principais métodos HTTP utilizados em APIs REST e como cada um representa uma operação sobre um recurso.

---

# O que são?

HTTP Methods são métodos utilizados pelo cliente para informar qual operação deseja realizar sobre um recurso da API.

Em uma API REST, cada método possui uma finalidade específica.

Principais métodos:

```text
GET

POST

PUT

PATCH

DELETE
```

---

# GET

## Buscar recursos

O método GET é utilizado para consultar informações.

Ele não deve alterar dados da aplicação.

Exemplos:

Buscar todos:

```http
GET /alunos
```

Buscar por ID:

```http
GET /alunos/1
```

---

## Exemplo no Spring Boot

```java
@GetMapping
public ResponseEntity<List<AlunoResponseDto>> findAll(){

    return ResponseEntity.ok(
            service.findAll()
    );

}
```

---

# POST

## Criar recursos

O método POST é utilizado para criar novos registros.

Exemplo:

```http
POST /alunos
```

Body:

```json
{
    "nome": "João",
    "email": "joao@email.com"
}
```

---

## Exemplo no Spring Boot

```java
@PostMapping
public ResponseEntity<AlunoResponseDto> create(
        @RequestBody AlunoCreateDto dto){

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(service.create(dto));

}
```

---

# PUT

## Atualizar recurso completo

O método PUT normalmente representa uma substituição completa do recurso.

Exemplo:

```http
PUT /alunos/1
```

Body:

```json
{
    "nome": "João Silva",
    "email": "joao@email.com"
}
```

Todos os campos esperados devem ser enviados.

---

## Exemplo no Spring Boot

```java
@PutMapping("/{id}")
public ResponseEntity<?> update(
        @PathVariable Integer id,
        @RequestBody AlunoUpdateDto dto){

    return ResponseEntity.ok(
            service.update(id, dto)
    );

}
```

---

# PATCH

## Atualização parcial

O PATCH é utilizado quando apenas alguns campos precisam ser alterados.

Exemplo:

```http
PATCH /alunos/1
```

Body:

```json
{
    "email": "novo@email.com"
}
```

Apenas o campo enviado é alterado.

---

# PUT x PATCH

PUT:

```text
Substitui o recurso inteiro.
```

Exemplo:

```json
{
    "nome": "João",
    "email": "email@email.com"
}
```

---

PATCH:

```text
Atualiza apenas partes do recurso.
```

Exemplo:

```json
{
    "email": "novo@email.com"
}
```

---

# DELETE

## Remover recursos

O método DELETE remove um recurso.

Exemplo:

```http
DELETE /alunos/1
```

---

## Exemplo no Spring Boot

```java
@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(
        @PathVariable Integer id){

    service.delete(id);

    return ResponseEntity.noContent()
            .build();

}
```

---

# Idempotência

Alguns métodos HTTP são considerados idempotentes.

Significa:

```text
Executar várias vezes produz o mesmo resultado.
```

---

## GET

Idempotente:

```text
Buscar dados várias vezes

↓

Mesmo resultado
```

---

## PUT

Idempotente:

```text
Atualizar usuário para o mesmo valor

↓

Resultado igual
```

---

## DELETE

Normalmente idempotente:

```text
Excluir recurso existente

↓

Executar novamente mantém estado final
```

---

## POST

Não é idempotente:

```text
Criar pedido

↓

Executar novamente

↓

Novo pedido criado
```

---

# Métodos HTTP na arquitetura

Fluxo:

```text
Controller

↓

Método HTTP

↓

Service

↓

Repository
```

Exemplo:

```text
POST /alunos

↓

Criar aluno

↓

AlunoService.create()

↓

AlunoRepository.save()
```

---

# Mapeamento CRUD

Uma relação comum:

| Operação | Método HTTP |
|---|---|
| Criar | POST |
| Buscar todos | GET |
| Buscar por ID | GET |
| Atualizar completo | PUT |
| Atualizar parcial | PATCH |
| Remover | DELETE |

---

# Cola rápida

### GET

Buscar dados.

---

### POST

Criar dados.

---

### PUT

Atualizar recurso completo.

---

### PATCH

Atualizar parcialmente.

---

### DELETE

Excluir recurso.

---

# Quando utilizar?

Utilize os métodos HTTP conforme a intenção da operação.

Exemplo:

Criar usuário:

```text
POST /users
```

Buscar usuário:

```text
GET /users/1
```

Atualizar usuário:

```text
PUT /users/1
```

Remover usuário:

```text
DELETE /users/1
```

---

# Erros comuns

- Usar GET para criar dados.
- Usar POST para qualquer operação.
- Confundir PUT com PATCH.
- Não retornar status HTTP adequado.
- Criar URLs com verbos.

Exemplo ruim:

```text
POST /criarAluno
```

Melhor:

```text
POST /alunos
```

---

# Boas práticas

- Utilizar métodos conforme a semântica HTTP.
- Criar URLs baseadas em recursos.
- Retornar códigos HTTP corretos.
- Manter padrões consistentes na API.
- Evitar criar endpoints desnecessários.

---

# Resumo

HTTP Methods definem as operações realizadas sobre os recursos de uma API REST.

Fluxo:

```text
Cliente

↓

Método HTTP

↓

Controller

↓

Service

↓

Repository

↓

Banco
```

Utilizar corretamente os métodos HTTP torna a API mais previsível, organizada e fácil de consumir.