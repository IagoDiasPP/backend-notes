# DTO

**Objetivo:** Entender o papel dos DTOs na arquitetura de uma aplicação e por que eles ajudam a separar o modelo interno da API dos dados expostos ao cliente.

---

# O que é?

DTO (Data Transfer Object) é um objeto utilizado para transportar dados entre diferentes camadas da aplicação.

Ele representa uma estrutura criada especificamente para comunicação, não para representar a entidade do banco.

Exemplo:

```text
Cliente

↓

DTO

↓

Service

↓

Entity

↓

Banco de Dados
```

---

# Por que utilizar?

Sem DTO, normalmente a aplicação retorna diretamente as entidades:

```java
@Entity
public class Aluno {

    private Integer id;

    private String nome;

    private String senha;

}
```

Problema:

A entidade possui informações que podem não ser apropriadas para retornar ao cliente.

Exemplo:

```json
{
    "id": 1,
    "nome": "João",
    "senha": "123456"
}
```

A senha nunca deveria ser exposta.

---

# Separação entre Entity e DTO

A Entity representa o banco:

```java
@Entity
public class Aluno {

    private Integer id;

    private String nome;

    private String email;

}
```

O DTO representa a comunicação:

```java
public record AlunoResponseDto(
        Integer id,
        String nome,
        String email
) {

}
```

Cada um possui uma responsabilidade diferente.

---

# Tipos comuns de DTO

Normalmente uma aplicação possui DTOs separados para cada operação.

---

## Request DTO

Recebe dados enviados pelo cliente.

Exemplo:

```java
public record AlunoCreateDto(
        String nome,
        String email
) {

}
```

Fluxo:

```text
Cliente

↓

CreateDTO

↓

Service
```

---

## Response DTO

Define os dados retornados pela API.

Exemplo:

```java
public record AlunoResponseDto(
        Integer id,
        String nome,
        String email
) {

}
```

Fluxo:

```text
Service

↓

ResponseDTO

↓

Cliente
```

---

# DTO evita acoplamento

Sem DTO:

```text
API

↓

Entity

↓

Banco
```

Qualquer alteração na entidade pode afetar a API.

Com DTO:

```text
API

↓

DTO

↓

Entity

↓

Banco
```

As camadas ficam independentes.

---

# DTO e segurança

DTO permite controlar exatamente quais informações são expostas.

Exemplo:

Entity:

```java
public class User {

    private Long id;

    private String email;

    private String password;

    private Role role;

}
```

Response:

```java
public record UserResponseDto(
        Long id,
        String email
) {

}
```

A senha e informações internas não são retornadas.

---

# DTO e evolução da API

Imagine que a entidade muda:

Antes:

```java
private String nome;
```

Depois:

```java
private String primeiroNome;

private String sobrenome;
```

Com DTO:

```text
Banco mudou

↓

Apenas o Mapper é ajustado

↓

Contrato da API permanece
```

---

# DTO na arquitetura

Fluxo comum:

```text
Controller

↓

Request DTO

↓

Service

↓

Entity

↓

Repository

↓

Banco


Banco

↓

Entity

↓

Mapper

↓

Response DTO

↓

Controller
```

---

# DTO x Entity

| Entity | DTO |
|---|---|
| Representa tabela do banco | Representa comunicação |
| Possui regras de persistência | Possui dados de entrada/saída |
| Usa JPA | Não depende do banco |
| Interno da aplicação | Exposto pela API |

---

# Cola rápida

### DTO

Objeto criado para transportar dados.

---

### Request DTO

Recebe dados do cliente.

---

### Response DTO

Retorna dados para o cliente.

---

### Principal objetivo

↓

Separar API, regras de negócio e banco de dados.

---

# Quando utilizar?

Utilize DTO quando:

- Existe uma API pública.
- A entidade possui dados sensíveis.
- O formato da resposta é diferente do banco.
- O projeto precisa crescer.
- É necessário manter contratos estáveis.

---

# Erros comuns

- Retornar Entity diretamente no Controller.
- Colocar regra de negócio dentro do DTO.
- Criar DTO sem necessidade para objetos internos simples.
- Misturar DTO de entrada e saída.

---

# Boas práticas

- Criar DTOs específicos para cada finalidade.
- Não expor entidades diretamente.
- Manter DTOs simples.
- Utilizar Mappers para conversão.
- Definir claramente contratos de entrada e saída.

---

# Resumo

DTOs ajudam a separar o modelo interno da aplicação daquilo que é enviado ou recebido pela API.

Fluxo:

```text
Cliente

↓

Request DTO

↓

Service

↓

Entity

↓

Banco


Banco

↓

Entity

↓

Response DTO

↓

Cliente
```

O uso de DTO melhora segurança, organização e evolução da aplicação.