# Swagger/OpenAPI

**Objetivo:** Entender como documentar APIs REST utilizando OpenAPI e Swagger, facilitando o consumo e manutenção dos endpoints.

---

# O que é?

OpenAPI é uma especificação utilizada para descrever APIs REST de forma padronizada.

Ela define informações como:

- Endpoints disponíveis.
- Métodos HTTP.
- Parâmetros.
- Corpo das requisições.
- Respostas possíveis.
- Autenticação.

---

# O que é Swagger?

Swagger é um conjunto de ferramentas que utiliza a especificação OpenAPI para criar documentação interativa de APIs.

A documentação permite visualizar e testar endpoints diretamente pelo navegador.

Exemplo:

```text
API REST

↓

OpenAPI

↓

Swagger UI

↓

Documentação interativa
```

---

# Por que utilizar?

Sem documentação, um consumidor da API precisa analisar o código para descobrir:

- Quais endpoints existem.
- Quais dados enviar.
- Quais respostas receber.
- Quais erros podem ocorrer.

Com Swagger:

- A API fica documentada.
- O consumo fica mais simples.
- Testes manuais ficam mais rápidos.
- A comunicação entre equipes melhora.

---

# Swagger UI

O Swagger UI cria uma interface visual.

Exemplo:

```text
GET /alunos

[Try it out]

Execute
```

O desenvolvedor consegue testar:

- GET.
- POST.
- PUT.
- DELETE.

Sem precisar abrir outra ferramenta.

---

# Dependência Spring Boot

A biblioteca mais utilizada atualmente é:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.8.9</version>
</dependency>
```

Ela gera automaticamente a documentação da aplicação.

---

# Acessando Swagger

Após configurar:

```text
http://localhost:8080/swagger-ui.html
```

ou:

```text
http://localhost:8080/swagger-ui/index.html
```

---

# Configuração básica

É possível personalizar as informações da API.

Exemplo:

```java
@Configuration
public class OpenApiConfig {


    @Bean
    public OpenAPI customOpenAPI(){

        return new OpenAPI()
                .info(new Info()
                .title("API Alunos")
                .version("1.0")
                .description(
                    "Documentação da API"
                ));

    }

}
```

---

# Documentando Controllers

Podemos adicionar informações aos endpoints.

Exemplo:

```java
@Operation(
    summary = "Busca aluno por ID",
    description = "Retorna um aluno pelo identificador"
)
@GetMapping("/{id}")
public ResponseEntity<?> findById(
        @PathVariable Integer id){

}
```

---

# Documentando respostas

Exemplo:

```java
@ApiResponse(
    responseCode = "200",
    description = "Aluno encontrado"
)
```

Podemos documentar:

- Sucesso.
- Erros.
- Permissões.
- Validações.

---

# Documentando Models

Exemplo:

```java
@Schema(
    description = "Dados do aluno"
)
public record AlunoResponseDto(

    @Schema(
        description = "Identificador do aluno"
    )
    Integer id,

    String nome

){

}
```

---

# Swagger com JWT

Em APIs protegidas, o Swagger precisa enviar o token.

Fluxo:

```text
Usuário faz login

↓

Recebe JWT

↓

Clica em Authorize

↓

Envia Bearer Token

↓

Testa endpoints protegidos
```

---

# Configurando autenticação Bearer

Exemplo:

```java
@Bean
public OpenAPI customOpenAPI(){

    return new OpenAPI()
        .addSecurityItem(
            new SecurityRequirement()
                .addList("bearerAuth")
        )
        .components(
            new Components()
            .addSecuritySchemes(
                "bearerAuth",
                new SecurityScheme()
                    .type(SecurityScheme.Type.HTTP)
                    .scheme("bearer")
                    .bearerFormat("JWT")
            )
        );

}
```

---

# Swagger no projeto analise-dados

No seu projeto, o fluxo ficaria:

```text
Controller

↓

Swagger/OpenAPI documenta endpoint

↓

Cliente visualiza contrato da API

↓

Executa requisição

↓

Service

↓

Repository
```

---

# Swagger x Postman

## Swagger

Focado em:

- Documentação.
- Exploração da API.
- Testes rápidos.

---

## Postman

Focado em:

- Testes de requisições.
- Coleções.
- Automação.
- Ambientes.

---

# Cola rápida

### OpenAPI

Especificação para documentar APIs.

---

### Swagger

Ferramentas para visualizar e testar APIs.

---

### Swagger UI

Interface visual da documentação.

---

### Springdoc

Biblioteca que integra Swagger ao Spring Boot.

---

# Quando utilizar?

Utilize Swagger quando:

- A API será consumida por outras pessoas.
- Existe integração com front-end.
- O projeto precisa de documentação.
- A equipe precisa testar endpoints.

---

# Erros comuns

- Não documentar APIs importantes.
- Não informar respostas de erro.
- Esquecer autenticação JWT.
- Deixar documentação desatualizada.
- Expor informações sensíveis.

---

# Boas práticas

- Documentar endpoints principais.
- Informar parâmetros corretamente.
- Documentar códigos HTTP.
- Configurar autenticação quando necessário.
- Manter descrição clara dos recursos.

---

# Resumo

Swagger/OpenAPI permite criar uma documentação interativa para APIs REST.

Fluxo:

```text
Código Spring Boot

↓

OpenAPI

↓

Swagger UI

↓

Documentação e testes
```

Uma API bem documentada facilita integração, manutenção e entendimento do sistema.