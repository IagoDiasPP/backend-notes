# Testes de Integração Spring Boot

**Objetivo:** Aprender a realizar testes de integração utilizando Spring Boot, verificando o funcionamento conjunto de Controllers, Services, Repositories e Banco de Dados.

---

# O que é?

Diferente do teste unitário, o teste de integração verifica se vários componentes da aplicação funcionam corretamente em conjunto.

Exemplo:

```text
Requisição

      ↓

Controller

      ↓

Service

      ↓

Repository

      ↓

Banco de Dados

      ↓

Resposta
```

Aqui não utilizamos mocks para essas camadas.

---

# Quando utilizar?

Utilize testes de integração para validar:

- Fluxo completo da aplicação.
- Persistência no banco.
- Consultas.
- Endpoints reais.
- Configurações do Spring.

Evite utilizar para testar apenas regras de negócio.

---

# Estrutura básica

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class AlunoIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

}
```

---

# Explicando as anotações

## @SpringBootTest

Inicializa praticamente toda a aplicação.

São carregados:

- Controllers.
- Services.
- Repositories.
- Banco.
- Spring Security.
- Beans.

É o teste mais próximo da aplicação real.

---

## WebEnvironment.RANDOM_PORT

Inicia a aplicação utilizando uma porta aleatória.

Exemplo:

```text
localhost:54873
```

Isso evita conflitos com outras aplicações em execução.

---

## @Autowired

Utilizado para obter os componentes reais do Spring.

Exemplo:

```java
@Autowired
private TestRestTemplate restTemplate;
```

---

# TestRestTemplate

É utilizado para realizar requisições HTTP reais durante os testes.

Exemplo:

```java
ResponseEntity<AlunoResponseDto> response =
        restTemplate.getForEntity(
                "/alunos/1",
                AlunoResponseDto.class
        );
```

---

# Exemplo

```java
@Test
void deveBuscarAlunoPorId() {

    ResponseEntity<AlunoResponseDto> response =
            restTemplate.getForEntity(
                    "/alunos/1",
                    AlunoResponseDto.class
            );

    assertEquals(HttpStatus.OK, response.getStatusCode());
}
```

---

# Métodos mais utilizados

## GET

```java
restTemplate.getForEntity(...)
```

---

## POST

```java
restTemplate.postForEntity(...)
```

---

## PUT

```java
restTemplate.exchange(...)
```

---

## DELETE

```java
restTemplate.exchange(...)
```

---

# Comparando os tipos de testes

| Tipo | Banco | Spring | Objetivo |
|------|------|--------|----------|
| Unitário | ❌ | ❌ | Regra de negócio |
| Controller | ❌ | Parcial | Endpoint |
| Integração | ✅ | ✅ | Fluxo completo |

---

# Cola rápida

### @SpringBootTest

Inicializa praticamente toda a aplicação.

↓

Utilizado em testes de integração.

---

### TestRestTemplate

Executa requisições HTTP reais.

Exemplo:

```java
restTemplate.getForEntity(...)
```

---

### @Autowired

Obtém um Bean real do Spring.

Exemplo:

```java
@Autowired
private TestRestTemplate restTemplate;
```

---

### RANDOM_PORT

Inicia a aplicação em uma porta aleatória.

↓

Evita conflito entre aplicações.

---

# @Mock x @MockBean x Nenhum

## Teste de Service

```java
@Mock
```

Mocka apenas uma dependência.

Exemplo:

```java
AlunoRepository
```

---

## Teste de Controller

```java
@MockBean
```

Substitui um Bean do Spring.

Exemplo:

```java
AlunoService
```

---

## Teste de Integração

```text
Nenhum dos dois
```

Todos os componentes são reais.

---

# Erros comuns

- Utilizar `@Mock` em testes de integração.
- Esperar que o banco esteja vazio sem prepará-lo.
- Não limpar os dados entre testes.
- Executar vários testes dependentes entre si.
- Utilizar porta fixa.

---

# Boas práticas

- Cada teste deve ser independente.
- Utilizar banco específico para testes.
- Validar o fluxo completo.
- Evitar dependência entre testes.
- Utilizar `RANDOM_PORT`.

---

# Resumo

Os testes de integração verificam o funcionamento completo da aplicação.

Fluxo:

```text
Cliente

      ↓

Controller

      ↓

Service

      ↓

Repository

      ↓

Banco

      ↓

Resposta
```

Enquanto os testes unitários validam apenas uma classe isolada, os testes de integração garantem que todos os componentes trabalham corretamente em conjunto.