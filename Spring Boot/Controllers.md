# Controllers

**Objetivo:** Entender a função dos Controllers em uma aplicação Spring Boot e como eles recebem e respondem às requisições HTTP.

---

# O que é?

O Controller é a camada responsável por receber as requisições do cliente e devolver uma resposta.

Ele funciona como a porta de entrada da aplicação.

Fluxo:

```text
Cliente

↓

Controller

↓

Service

↓

Resposta
```

O Controller **não deve conter regras de negócio**, apenas receber dados, chamar o Service e retornar a resposta.

---

# Quando utilizar?

Utilize Controllers para:

- Receber requisições HTTP.
- Validar os dados de entrada.
- Chamar o Service.
- Retornar respostas HTTP.

---

# Principais anotações

### @RestController

Indica que a classe é um Controller REST.

Exemplo:

```java
@RestController
public class AlunoController {

}
```

---

### @RequestMapping

Define o caminho base da API.

```java
@RequestMapping("/v1/alunos")
```

---

### @GetMapping

Mapeia requisições GET.

```java
@GetMapping("/{id}")
```

---

### @PostMapping

Mapeia requisições POST.

```java
@PostMapping
```

---

### @PutMapping

Mapeia requisições PUT.

```java
@PutMapping("/{id}")
```

---

### @DeleteMapping

Mapeia requisições DELETE.

```java
@DeleteMapping("/{id}")
```

---

# Exemplo

```java
@RestController
@RequestMapping("/v1/alunos")
@RequiredArgsConstructor
public class AlunoController {

    private final AlunoService alunoService;

    @GetMapping("/{id}")
    public ResponseEntity<AlunoResponseDto> findById(
            @PathVariable Integer id) {

        return ResponseEntity.ok(
                alunoService.findById(id)
        );
    }

}
```

---

# Recebendo parâmetros

### @PathVariable

Recebe valores enviados na URL.

```java
@GetMapping("/{id}")
public ResponseEntity<?> findById(
        @PathVariable Integer id) {

}
```

---

### @RequestParam

Recebe parâmetros da query.

Exemplo:

```text
/alunos?name=Iago
```

```java
@RequestParam String name
```

---

### @RequestBody

Recebe o JSON enviado pelo cliente.

```java
@PostMapping
public ResponseEntity<?> create(
        @RequestBody AlunoCreateDto dto) {

}
```

---

# ResponseEntity

Permite controlar a resposta HTTP.

Exemplo:

```java
return ResponseEntity.ok(dto);
```

ou

```java
return ResponseEntity.status(HttpStatus.CREATED)
        .body(dto);
```

---

# Cola rápida

### Controller

Recebe requisições HTTP.

↓

Chama o Service.

↓

Retorna a resposta.

---

### @RestController

Transforma a classe em um Controller REST.

---

### @RequestMapping

Define a rota base.

---

### @PathVariable

Recebe valores da URL.

---

### @RequestBody

Recebe um JSON.

---

### ResponseEntity

Permite controlar:

- Status HTTP
- Headers
- Corpo da resposta

---

# Erros comuns

- Colocar regras de negócio no Controller.
- Acessar o Repository diretamente.
- Retornar Entity em vez de DTO.
- Não utilizar `@Valid` quando necessário.

---

# Boas práticas

- Controllers devem ser simples.
- Toda regra de negócio deve ficar no Service.
- Utilizar DTOs para entrada e saída.
- Retornar `ResponseEntity`.
- Validar os dados recebidos com `@Valid`.

---

# Resumo

O Controller é a porta de entrada da aplicação.

Fluxo:

```text
Cliente

↓

Controller

↓

Service

↓

Resposta
```

Seu objetivo é receber requisições, delegar o processamento ao Service e retornar a resposta adequada ao cliente.