# DTO

**Objetivo:** Entender como utilizar DTOs para transportar dados entre a API e as camadas internas da aplicação, evitando expor diretamente as entidades do banco de dados.

---

# O que é?

DTO (Data Transfer Object) é um objeto utilizado para transportar dados entre partes da aplicação.

Ele define quais informações serão recebidas pela API e quais informações serão retornadas ao cliente.

Exemplo:

```text
Cliente

↓

Controller

↓

DTO

↓

Service

↓

Entity

↓

Repository
```

O DTO não representa uma tabela do banco de dados.

Ele representa os dados que a aplicação precisa receber ou enviar.

---

# Por que utilizar?

Sem DTO, poderíamos retornar diretamente uma Entity:

```java
@GetMapping("/{id}")
public Aluno findById(@PathVariable Integer id) {
    return alunoRepository.findById(id).get();
}
```

Problemas:

- Expõe a estrutura interna da aplicação.
- Pode retornar informações que não deveriam ser públicas.
- Cria acoplamento entre API e banco de dados.

Exemplo:

```java
@Entity
public class Aluno {

    private Integer id;

    private String nome;

    private String email;

    private String senha;

}
```

Ao retornar essa Entity diretamente, o campo `senha` poderia ser exposto.

---

# Tipos de DTO

Normalmente utilizamos DTOs diferentes para entrada e saída de dados.

---

## Request DTO

Utilizado para receber informações do cliente.

Exemplo:

```java
public record AlunoCreateDto(
        String nome,
        String email
) {

}
```

Usado em uma requisição:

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

## Response DTO

Utilizado para retornar informações ao cliente.

Exemplo:

```java
public record AlunoResponseDto(
        Integer id,
        String nome,
        String email
) {

}
```

Resposta:

```json
{
    "id": 1,
    "nome": "João",
    "email": "joao@email.com"
}
```

---

# Comunicação com o Controller

O Controller recebe o DTO através do `@RequestBody`.

Exemplo:

```java
@PostMapping
public ResponseEntity<AlunoResponseDto> create(
        @RequestBody AlunoCreateDto dto) {

    return ResponseEntity.ok(
            alunoService.create(dto)
    );
}
```

O Controller não deve criar regras de negócio.

Ele apenas recebe os dados e chama o Service.

---

# Comunicação com o Service

O Service utiliza o DTO para criar ou atualizar uma Entity.

Exemplo:

```java
public AlunoResponseDto create(AlunoCreateDto dto) {

    Aluno aluno = new Aluno();

    aluno.setNome(dto.nome());
    aluno.setEmail(dto.email());

    alunoRepository.save(aluno);

    return new AlunoResponseDto(
            aluno.getId(),
            aluno.getNome(),
            aluno.getEmail()
    );
}
```

Fluxo:

```text
DTO

↓

Service

↓

Entity

↓

Repository
```

---

# DTO com Records

No Java moderno, é comum criar DTOs utilizando `record`.

Exemplo:

```java
public record AlunoResponseDto(
        Integer id,
        String nome,
        String email
) {

}
```

Vantagens:

- Menos código.
- Imutabilidade.
- Ideal para objetos de transporte.

---

# Cola rápida

### DTO

Objeto utilizado para transportar dados.

---

### Responsabilidade

↓

Definir os dados que entram e saem da aplicação.

---

### DTO ajuda a:

- Evitar exposição de entidades.
- Organizar a comunicação entre camadas.
- Controlar dados recebidos e retornados.

---

### DTO NÃO deve:

- Possuir regras de negócio.
- Acessar banco de dados.
- Controlar requisições HTTP.

---

# Quando utilizar DTO?

Utilize DTO para:

- Criar endpoints REST.
- Receber dados de formulários ou JSON.
- Retornar respostas personalizadas.
- Ocultar campos sensíveis.

---

# Erros comuns

- Retornar Entity diretamente pelo Controller.
- Criar um único DTO para todas as operações.
- Colocar lógica de negócio dentro do DTO.
- Expor informações sensíveis.

---

# Boas práticas

- Criar DTOs específicos para cada operação.
- Utilizar nomes claros:

```text
AlunoCreateDto

AlunoUpdateDto

AlunoResponseDto
```

- Utilizar `record` para DTOs simples.
- Manter DTOs pequenos e objetivos.

---

# Resumo

DTO é um objeto utilizado para transportar dados entre o cliente e a aplicação.

Ele ajuda a separar a camada da API das entidades internas.

Fluxo:

```text
Controller

↓

DTO

↓

Service

↓

Entity

↓

Repository

↓

Banco de Dados
```

Em aplicações Spring Boot, DTOs são utilizados para controlar o contrato da API e evitar exposição direta das entidades.