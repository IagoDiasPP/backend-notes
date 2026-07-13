# Status Codes

**Objetivo:** Entender os códigos de status HTTP utilizados em APIs REST e como eles informam o resultado de uma requisição.

---

# O que são?

Status Codes são códigos retornados pelo servidor para indicar o resultado de uma requisição HTTP.

Eles permitem que o cliente saiba se uma operação:

- Foi concluída com sucesso.
- Possui algum erro.
- Precisa de alguma ação adicional.

Exemplo:

```http
200 OK
```

Significa que a requisição foi processada com sucesso.

---

# Categorias de Status Codes

Os códigos HTTP são divididos em grupos:

```text
1xx → Informações

2xx → Sucesso

3xx → Redirecionamento

4xx → Erro do cliente

5xx → Erro do servidor
```

---

# 1xx - Informacionais

Indicam que a requisição foi recebida e está sendo processada.

Exemplo:

```http
100 Continue
```

São pouco utilizados em APIs REST comuns.

---

# 2xx - Sucesso

Indicam que a operação foi realizada corretamente.

---

# 200 OK

Resposta de sucesso padrão.

Utilizado normalmente em:

- GET.
- PUT.
- PATCH.

Exemplo:

```http
GET /alunos/1

200 OK
```

Resposta:

```json
{
    "id": 1,
    "nome": "João"
}
```

---

# 201 Created

Indica que um novo recurso foi criado.

Utilizado normalmente com POST.

Exemplo:

```http
POST /alunos

201 Created
```

Resposta:

```json
{
    "id": 10,
    "nome": "Maria"
}
```

No Spring Boot:

```java
return ResponseEntity
        .status(HttpStatus.CREATED)
        .body(aluno);
```

---

# 204 No Content

Indica sucesso, mas sem retorno de conteúdo.

Utilizado normalmente em DELETE.

Exemplo:

```http
DELETE /alunos/1

204 No Content
```

No Spring:

```java
return ResponseEntity
        .noContent()
        .build();
```

---

# 3xx - Redirecionamento

Indicam que o cliente precisa realizar outra ação.

Exemplos:

```text
301 Moved Permanently

302 Found
```

São mais comuns em aplicações web tradicionais.

---

# 4xx - Erros do Cliente

Indicam que a requisição possui algum problema.

O erro está relacionado aos dados enviados ou permissões.

---

# 400 Bad Request

A requisição possui dados inválidos.

Exemplos:

- JSON mal formatado.
- Campos obrigatórios ausentes.
- Dados inválidos.

Exemplo:

```json
{
    "email": "abc"
}
```

---

# 401 Unauthorized

Usuário não autenticado.

Exemplos:

- Token ausente.
- JWT inválido.
- Credenciais incorretas.

Exemplo:

```text
Sem Authorization Header

↓

401 Unauthorized
```

---

# 403 Forbidden

Usuário autenticado, mas sem permissão.

Exemplo:

```text
Usuário comum tentando acessar área ADMIN
```

Fluxo:

```text
Login realizado

↓

Usuário identificado

↓

Sem permissão

↓

403 Forbidden
```

---

# 404 Not Found

Recurso não encontrado.

Exemplo:

```http
GET /alunos/999
```

Quando o aluno não existe:

```http
404 Not Found
```

---

# 409 Conflict

Indica conflito com o estado atual do recurso.

Exemplo:

Cadastrar email já existente:

```text
Email já utilizado

↓

409 Conflict
```

---

# 5xx - Erros do Servidor

Indicam falhas internas da aplicação.

---

# 500 Internal Server Error

Erro inesperado no servidor.

Exemplos:

- NullPointerException.
- Falha de integração.
- Erro não tratado.

---

# 503 Service Unavailable

Serviço temporariamente indisponível.

Exemplos:

- Banco fora do ar.
- Serviço externo indisponível.

---

# Status Codes no Spring Boot

O Spring possui a classe:

```java
HttpStatus
```

Exemplo:

```java
HttpStatus.OK
```

```java
HttpStatus.CREATED
```

```java
HttpStatus.NOT_FOUND
```

---

# ResponseEntity

Utilizado para controlar a resposta HTTP.

Exemplo:

```java
@GetMapping("/{id}")
public ResponseEntity<AlunoResponseDto> findById(
        @PathVariable Integer id){

    return ResponseEntity.ok(
            service.findById(id)
    );

}
```

---

# Status Codes e Exception Handler

O tratamento de exceções define automaticamente os códigos.

Exemplo:

```java
@ExceptionHandler(
        ResourceNotFoundException.class)
public ResponseEntity<?> handleNotFound(){

    return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .build();

}
```

Fluxo:

```text
Service

↓

Exceção

↓

Exception Handler

↓

404 Not Found
```

---

# Guia rápido para APIs REST

| Situação | Status |
|---|---|
| Busca realizada | 200 OK |
| Cadastro realizado | 201 Created |
| Exclusão realizada | 204 No Content |
| Dados inválidos | 400 Bad Request |
| Não autenticado | 401 Unauthorized |
| Sem permissão | 403 Forbidden |
| Recurso inexistente | 404 Not Found |
| Conflito de dados | 409 Conflict |
| Erro interno | 500 Internal Server Error |

---

# Cola rápida

### 2xx

Sucesso.

---

### 4xx

Problema na requisição do cliente.

---

### 5xx

Problema no servidor.

---

### Mais utilizados:

```text
200

201

204

400

401

403

404

409

500
```

---

# Erros comuns

- Retornar sempre 200 para qualquer situação.
- Usar 500 para erros de validação.
- Confundir 401 com 403.
- Não retornar 201 ao criar recursos.
- Expor detalhes internos no erro 500.

---

# Boas práticas

- Utilizar códigos conforme a situação.
- Padronizar respostas de erro.
- Usar Exception Handler global.
- Não retornar informações sensíveis.
- Manter consistência em toda API.

---

# Resumo

Status Codes comunicam o resultado das operações HTTP.

Fluxo:

```text
Cliente

↓

Requisição

↓

API processa

↓

Status Code + Resposta

↓

Cliente interpreta resultado
```

Escolher corretamente os códigos HTTP torna a API mais profissional, previsível e fácil de integrar.