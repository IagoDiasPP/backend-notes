# Testes de Controller com MockMvc

**Objetivo:** Aprender a testar os endpoints da API utilizando MockMvc, verificando requisições HTTP, respostas, status e JSON retornado.

---

# O que é?

MockMvc é uma ferramenta do Spring utilizada para simular requisições HTTP sem iniciar um servidor real.

Com ele é possível testar:

- GET
- POST
- PUT
- DELETE

como se um cliente estivesse chamando sua API.

Fluxo:

```text
Requisição HTTP

        ↓

Controller

        ↓

Service (Mock)

        ↓

Resposta HTTP
```

---

# Quando utilizar?

Utilize MockMvc para testar:

- Endpoints.
- Status HTTP.
- Corpo da resposta.
- Validações.
- JSON enviado e recebido.

Evite utilizar para testar regras de negócio.

Essas pertencem ao Service.

---

# Dependências

A dependência abaixo já inclui MockMvc.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

---

# Estrutura básica

```java
@WebMvcTest(AlunoController.class)
class AlunoControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private AlunoService alunoService;

    @Autowired
    private ObjectMapper objectMapper;

}
```

---

# Explicando cada anotação

## @WebMvcTest

Carrega apenas a camada web da aplicação.

Não inicia:

- Banco de dados.
- Repository.
- Services reais.

---

## @MockBean

Substitui um Bean do Spring por um mock.

Exemplo:

```java
@MockBean
private AlunoService alunoService;
```

Sempre que o Controller chamar o Service, utilizará esse mock.

---

## MockMvc

Permite executar requisições HTTP.

Exemplo:

```java
mockMvc.perform(...)
```

---

## ObjectMapper

Converte objetos Java em JSON e JSON em objetos Java.

Exemplo:

```java
objectMapper.writeValueAsString(dto)
```

---

# Exemplo de teste

Imagine o endpoint:

```http
POST /alunos
```

Teste:

```java
@Test
void deveCriarAluno() throws Exception {

    AlunoResponseDto response = new AlunoResponseDto();

    when(alunoService.create(any()))
            .thenReturn(response);

    mockMvc.perform(post("/alunos")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(new AlunoCreateDto())))
            .andExpect(status().isCreated());

}
```

---

# Verificando JSON

É possível verificar o conteúdo retornado.

Exemplo:

```java
.andExpect(jsonPath("$.name").value("Iago"))
```

Outro exemplo:

```java
.andExpect(jsonPath("$.email").value("iago@email.com"))
```

---

# Verificando status

```java
.andExpect(status().isOk())
```

ou

```java
.andExpect(status().isCreated())
```

ou

```java
.andExpect(status().isBadRequest())
```

---

# Cola rápida

### @WebMvcTest

Carrega apenas o Controller.

↓

Não sobe a aplicação inteira.

---

### @MockBean

Cria um mock de um Bean do Spring.

Normalmente:

```java
@MockBean
private AlunoService alunoService;
```

---

### MockMvc.perform()

Executa uma requisição HTTP.

Exemplo:

```java
mockMvc.perform(post("/alunos"))
```

---

### content()

Envia o corpo da requisição.

```java
.content(objectMapper.writeValueAsString(dto))
```

---

### contentType()

Define o tipo do conteúdo.

```java
.contentType(MediaType.APPLICATION_JSON)
```

---

### andExpect()

Verifica o resultado da requisição.

Exemplos:

```java
.andExpect(status().isCreated())

.andExpect(status().isOk())

.andExpect(jsonPath("$.name").value("Iago"))
```

---

### ObjectMapper

Converte objeto Java para JSON.

```java
objectMapper.writeValueAsString(dto)
```

---

# Erros comuns

- Esquecer o `contentType()`.
- Não converter o DTO para JSON.
- Testar regras de negócio no Controller.
- Não mockar o Service.
- Esquecer de configurar o retorno do mock.

---

# Boas práticas

- Testar um endpoint por método.
- Validar o status HTTP.
- Validar o JSON retornado.
- Utilizar MockMvc apenas para Controller.
- Deixar as regras de negócio para os testes de Service.

---

# Resumo

MockMvc permite testar a API sem iniciar um servidor.

Fluxo:

```text
MockMvc

      ↓

Controller

      ↓

Service (Mock)

      ↓

Resposta HTTP
```

Ferramentas utilizadas:

- MockMvc
- ObjectMapper
- Mockito
- JUnit 5

É a principal ferramenta para testar Controllers em aplicações Spring Boot.