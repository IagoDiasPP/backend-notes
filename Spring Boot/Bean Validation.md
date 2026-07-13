# Bean Validation

**Objetivo:** Aprender a validar dados recebidos pela API utilizando as anotações do Bean Validation e evitar que informações inválidas cheguem às regras de negócio.

---

# O que é?

Bean Validation é uma especificação Java utilizada para validar objetos através de anotações.

No Spring Boot, ela é utilizada principalmente para validar dados recebidos em DTOs.

Exemplo:

```java
public record AlunoCreateDto(

        @NotBlank
        String nome,

        @Email
        String email

) {

}
```

Antes de chegar ao Service, o Spring verifica se os dados enviados são válidos.

Fluxo:

```text
Cliente

↓

Controller

↓

Validação do DTO

↓

Service

↓

Repository
```

---

# Dependência

Em projetos Spring Boot, utilizamos:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

---

# Ativando a validação

No Controller, utilizamos a anotação:

```java
@Valid
```

Exemplo:

```java
@PostMapping
public ResponseEntity<AlunoResponseDto> create(
        @Valid @RequestBody AlunoCreateDto dto) {

    return ResponseEntity.ok(
            alunoService.create(dto)
    );
}
```

O `@Valid` informa ao Spring que o objeto deve ser validado antes de continuar o fluxo.

---

# Principais anotações

## @NotNull

Não permite valores nulos.

Exemplo:

```java
@NotNull
private Integer idade;
```

---

## @NotBlank

Não permite valores nulos, vazios ou apenas espaços.

Muito utilizado para Strings.

Exemplo:

```java
@NotBlank
private String nome;
```

---

## @NotEmpty

Não permite valores nulos ou vazios.

Exemplo:

```java
@NotEmpty
private List<String> telefones;
```

---

## @Size

Define tamanho mínimo ou máximo.

Exemplo:

```java
@Size(min = 3, max = 50)
private String nome;
```

---

## @Email

Valida formato de e-mail.

Exemplo:

```java
@Email
private String email;
```

---

## @Min e @Max

Define valores mínimos e máximos.

Exemplo:

```java
@Min(18)
@Max(100)
private Integer idade;
```

---

## @Pattern

Valida um padrão utilizando expressão regular.

Exemplo:

```java
@Pattern(
    regexp = "\\d{11}"
)
private String cpf;
```

---

# Mensagens personalizadas

Podemos definir mensagens de erro:

```java
@NotBlank(message = "Nome é obrigatório")
private String nome;
```

Resposta:

```json
{
    "nome": "Nome é obrigatório"
}
```

---

# Exemplo completo

DTO:

```java
public record AlunoCreateDto(

        @NotBlank(message = "Nome obrigatório")
        String nome,

        @Email(message = "Email inválido")
        String email

) {

}
```

Controller:

```java
@PostMapping
public ResponseEntity<AlunoResponseDto> create(
        @Valid @RequestBody AlunoCreateDto dto) {

    return ResponseEntity.ok(
            alunoService.create(dto)
    );
}
```

---

# Validação e Service

A validação de dados de entrada deve acontecer antes do Service.

O Service continua responsável pelas regras de negócio.

Exemplo:

Bean Validation:

```text
Email está preenchido?

Nome possui caracteres suficientes?
```

Service:

```text
Email já está cadastrado?

Usuário possui permissão?
```

---

# Cola rápida

### Bean Validation

Valida dados automaticamente utilizando anotações.

---

### Principal anotação

```java
@Valid
```

Ativa a validação no Controller.

---

### Mais utilizadas

```java
@NotNull

@NotBlank

@NotEmpty

@Size

@Email

@Min

@Max

@Pattern
```

---

### Responsabilidade

↓

Garantir que os dados recebidos possuem formato válido.

---

# Quando utilizar?

Utilize Bean Validation para:

- Validar DTOs de entrada.
- Validar campos obrigatórios.
- Validar formatos.
- Evitar dados inválidos na aplicação.

---

# Erros comuns

- Esquecer o `@Valid` no Controller.
- Colocar validações de negócio no DTO.
- Utilizar `@NotNull` em Strings quando deveria usar `@NotBlank`.
- Duplicar validações em várias camadas sem necessidade.

---

# Boas práticas

- Realizar validações de entrada nos DTOs.
- Criar mensagens claras de erro.
- Utilizar anotações adequadas para cada tipo de campo.
- Manter regras de negócio no Service.

---

# Resumo

Bean Validation permite validar dados recebidos pela API utilizando anotações.

Fluxo:

```text
Request

↓

DTO com validações

↓

@Valid

↓

Service

↓

Repository
```

É uma ferramenta essencial em aplicações Spring Boot para garantir que dados inválidos não cheguem às regras de negócio.