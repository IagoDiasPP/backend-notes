# Mapper

**Objetivo:** Entender o papel dos Mappers na arquitetura e como eles realizam a conversão entre Entities e DTOs.

---

# O que é?

Mapper é um componente responsável por transformar um objeto em outro.

Em aplicações Spring Boot, sua principal função é realizar a conversão entre:

```text
Entity

↓

DTO
```

e:

```text
DTO

↓

Entity
```

---

# Por que utilizar?

Durante o desenvolvimento de uma API, os objetos possuem responsabilidades diferentes.

Exemplo:

```text
Entity

Representa o banco de dados.


DTO

Representa a comunicação da API.
```

O Mapper evita espalhar conversões pelo código.

---

# Problema sem Mapper

Sem um Mapper, as conversões ficam dentro do Service.

Exemplo:

```java
public AlunoResponseDto findById(Integer id) {

    Aluno aluno = repository.findById(id)
            .orElseThrow();


    return new AlunoResponseDto(
            aluno.getId(),
            aluno.getNome(),
            aluno.getEmail()
    );

}
```

O Service começa a acumular responsabilidades:

- Regra de negócio.
- Busca de dados.
- Conversão de objetos.

---

# Com Mapper

O Service fica responsável apenas pela lógica.

Exemplo:

```java
public AlunoResponseDto findById(Integer id) {

    Aluno aluno = repository.findById(id)
            .orElseThrow();


    return mapper.toResponseDto(aluno);

}
```

Responsabilidades separadas:

```text
Service

↓

Regra de negócio


Mapper

↓

Conversão de objetos
```

---

# Tipos de conversão

## Entity para DTO

Utilizado quando retornamos dados para o cliente.

Exemplo:

```java
AlunoResponseDto dto =
        mapper.toDto(aluno);
```

Fluxo:

```text
Entity

↓

Response DTO

↓

JSON
```

---

## DTO para Entity

Utilizado quando recebemos dados da API.

Exemplo:

```java
Aluno aluno =
        mapper.toEntity(dto);
```

Fluxo:

```text
JSON

↓

Request DTO

↓

Entity

↓

Banco
```

---

# Mapper manual

Podemos criar conversões manualmente.

Exemplo:

```java
@Component
public class AlunoMapper {


    public AlunoResponseDto toDto(
            Aluno aluno) {

        return new AlunoResponseDto(
                aluno.getId(),
                aluno.getNome(),
                aluno.getEmail()
        );

    }

}
```

---

# MapStruct

O MapStruct é uma biblioteca que gera Mappers automaticamente.

Ele reduz código repetitivo de conversão.

Exemplo:

```java
@Mapper(componentModel = "spring")
public interface AlunoMapper {


    AlunoResponseDto toDto(Aluno aluno);


    Aluno toEntity(AlunoCreateDto dto);

}
```

O MapStruct gera a implementação automaticamente.

---

# Dependências do MapStruct

Para utilizar MapStruct:

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.6.3</version>
</dependency>
```

Plugin do Maven para geração de código:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>1.6.3</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

---

# Mapper na arquitetura

Fluxo completo:

```text
Controller

↓

Request DTO

↓

Mapper

↓

Entity

↓

Service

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

# Mapper x Service

O Mapper não deve:

- Validar regras de negócio.
- Acessar banco.
- Chamar APIs.
- Lançar exceções de negócio.

O Mapper deve apenas:

```text
Converter objetos
```

---

# Cola rápida

### Mapper

Converte objetos entre camadas.

---

### Principais conversões:

```text
DTO → Entity

Entity → DTO
```

---

### Benefícios:

- Código mais limpo.
- Menos repetição.
- Separação de responsabilidades.
- Fácil manutenção.

---

# Quando utilizar?

Utilize Mapper quando:

- Existem DTOs.
- A aplicação possui várias entidades.
- Existem diferentes formatos de resposta.
- O projeto precisa crescer.

---

# Erros comuns

- Colocar regras de negócio no Mapper.
- Fazer conversões manualmente espalhadas pelos Services.
- Criar Mappers gigantes.
- Misturar acesso ao banco com conversão.

---

# Boas práticas

- Manter Mappers pequenos.
- Utilizar MapStruct em projetos maiores.
- Ter métodos claros de conversão.
- Não colocar lógica de negócio.
- Manter DTOs e Entities independentes.

---

# Resumo

Mapper é responsável por transformar objetos entre diferentes camadas da aplicação.

Fluxo:

```text
Entity

↓

Mapper

↓

DTO
```

ou:

```text
DTO

↓

Mapper

↓

Entity
```

Ele mantém a arquitetura organizada e evita que Services fiquem responsáveis por conversões.