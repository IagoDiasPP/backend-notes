# HATEOAS e Boas Práticas REST

**Objetivo:** Entender o conceito de HATEOAS e conhecer boas práticas para criar APIs REST organizadas, previsíveis e fáceis de consumir.

---

# O que é HATEOAS?

HATEOAS significa:

```text
Hypermedia As The Engine Of Application State
```

É um conceito do REST onde a resposta da API contém links que indicam ações possíveis para o cliente.

A ideia é que a API ajude o consumidor a descobrir quais operações podem ser realizadas.

---

# Exemplo sem HATEOAS

Resposta comum:

```json
{
    "id": 1,
    "nome": "João",
    "status": "ATIVO"
}
```

O cliente precisa saber previamente quais ações existem.

---

# Exemplo com HATEOAS

Resposta contendo links:

```json
{
    "id": 1,
    "nome": "João",
    "status": "ATIVO",

    "_links": {

        "self": {
            "href": "/alunos/1"
        },

        "delete": {
            "href": "/alunos/1"
        }

    }
}
```

Agora a própria resposta informa possibilidades.

---

# Por que utilizar HATEOAS?

Benefícios:

- Facilita descoberta da API.
- Reduz dependência de documentação externa.
- Torna APIs mais exploráveis.

Porém, na prática, muitas APIs REST modernas não utilizam HATEOAS completamente.

---

# HATEOAS no Spring Boot

O Spring possui suporte através do Spring HATEOAS.

Dependência:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

---

# Exemplo

Objeto:

```java
EntityModel<AlunoResponseDto> resource =
        EntityModel.of(aluno);

resource.add(
        linkTo(
            methodOn(AlunoController.class)
            .findById(id)
        )
        .withSelfRel()
);
```

Retorno:

```json
{
    "id": 1,
    "nome": "João",

    "_links": {
        "self": {
            "href": "/alunos/1"
        }
    }
}
```

---

# HATEOAS é obrigatório?

Não.

Muitas APIs profissionais utilizam apenas:

- URLs bem definidas.
- Métodos HTTP corretos.
- Status codes adequados.
- Documentação com OpenAPI.

O mais importante é seguir boas práticas REST.

---

# Boas práticas REST

---

# 1. Utilizar recursos nas URLs

As URLs devem representar recursos.

Bom:

```http
GET /usuarios
```

```http
GET /usuarios/1
```

Ruim:

```http
GET /buscarUsuarios
```

```http
POST /criarUsuario
```

---

# 2. Utilizar métodos HTTP corretamente

Exemplo:

Criar:

```http
POST /usuarios
```

Buscar:

```http
GET /usuarios
```

Atualizar:

```http
PUT /usuarios/1
```

Excluir:

```http
DELETE /usuarios/1
```

---

# 3. Utilizar status codes corretamente

Exemplo:

Criado:

```text
201 Created
```

Não encontrado:

```text
404 Not Found
```

Erro de validação:

```text
400 Bad Request
```

---

# 4. Utilizar DTOs

Evitar retornar entidades diretamente.

Ruim:

```text
Controller

↓

Entity

↓

JSON
```

Melhor:

```text
Controller

↓

DTO

↓

JSON
```

Benefícios:

- Segurança.
- Controle dos dados.
- Evolução da API.

---

# 5. Padronizar respostas

Evitar respostas diferentes para cada endpoint.

Exemplo de erro padronizado:

```json
{
    "timestamp": "2026-07-09T10:00:00",
    "status": 404,
    "message": "Aluno não encontrado"
}
```

---

# 6. Paginação

Evitar retornar milhares de registros.

Ruim:

```http
GET /usuarios
```

Retornando:

```json
[
    100000 usuários
]
```

Melhor:

```http
GET /usuarios?page=0&size=20
```

---

# 7. Filtros e ordenação

Utilizar parâmetros:

Exemplo:

```http
GET /usuarios?status=ATIVO
```

Ordenação:

```http
GET /usuarios?sort=nome
```

---

# 8. Versionar quando necessário

Exemplo:

```http
/api/v1/usuarios
```

Nova versão:

```http
/api/v2/usuarios
```

---

# 9. Segurança

Uma API deve:

- Utilizar HTTPS.
- Validar entradas.
- Proteger endpoints.
- Utilizar autenticação quando necessário.

Exemplo:

```text
Authorization: Bearer JWT
```

---

# 10. Documentar a API

Utilizar ferramentas como:

- Swagger.
- OpenAPI.

Uma API sem documentação dificulta integração.

---

# Arquitetura REST no Spring Boot

Fluxo recomendado:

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

# Cola rápida

### REST

Comunicação baseada em recursos HTTP.

---

### HATEOAS

Respostas contendo links de ações possíveis.

---

### Boas práticas:

- URLs com recursos.
- Métodos HTTP corretos.
- Status codes adequados.
- DTOs.
- Paginação.
- Documentação.
- Segurança.

---

# Erros comuns

- Criar URLs com verbos.
- Retornar Entity diretamente.
- Ignorar códigos HTTP.
- Não documentar endpoints.
- Criar respostas inconsistentes.
- Retornar grandes quantidades de dados sem paginação.

---

# Resumo

Uma API REST bem construída deve ser:

```text
Organizada

↓

Previsível

↓

Documentada

↓

Segura

↓

Fácil de consumir
```

HATEOAS é um conceito avançado de REST, mas as principais práticas estão relacionadas à criação de contratos claros, uso correto do HTTP e boa organização da arquitetura.