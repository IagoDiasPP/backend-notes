# Builder

**Objetivo:** Entender o padrão Builder, o problema que ele resolve e como ele é utilizado em aplicações Java modernas, principalmente na criação de objetos complexos e imutáveis.

---

# O que é?

Builder é um Design Pattern criacional utilizado para construir objetos passo a passo.

Ele permite criar objetos complexos sem precisar de construtores enormes com muitos parâmetros.

Fluxo:

```text
Builder

↓

Configura objeto

↓

Cria objeto final
```

---

# Qual problema resolve?

Imagine uma classe Usuário:

```java
public class Usuario {

    private String nome;

    private String email;

    private String telefone;

    private String endereco;

    private String cpf;

}
```

Um construtor poderia ficar assim:

```java
new Usuario(
    "João",
    "email@email.com",
    "999999999",
    "Rua A",
    "123456789"
);
```

Problemas:

- Difícil saber a ordem dos parâmetros.
- Código pouco legível.
- Muitos parâmetros opcionais.
- Fácil passar valores errados.

---

# Solução com Builder

O objeto é criado passo a passo:

```java
Usuario usuario =
        Usuario.builder()
        .nome("João")
        .email("email@email.com")
        .build();
```

Agora fica claro o que cada valor representa.

---

# Estrutura do Builder

Normalmente possui:

```text
Classe Principal

↓

Builder

↓

Objeto criado
```

---

# Exemplo manual

Classe:

```java
public class Usuario {


    private String nome;

    private String email;


    private Usuario(
            Builder builder){

        this.nome = builder.nome;

        this.email = builder.email;

    }


    public static class Builder {


        private String nome;

        private String email;


        public Builder nome(String nome){

            this.nome = nome;

            return this;

        }


        public Builder email(String email){

            this.email = email;

            return this;

        }


        public Usuario build(){

            return new Usuario(this);

        }

    }

}
```

---

Uso:

```java
Usuario usuario =
        new Usuario.Builder()
        .nome("Maria")
        .email("maria@email.com")
        .build();
```

---

# Builder com Lombok

Em projetos Spring Boot é muito comum utilizar Lombok.

Dependência:

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <scope>provided</scope>
</dependency>
```

---

Utilizando:

```java
@Builder
public class Usuario {

    private String nome;

    private String email;

}
```

O Lombok gera automaticamente o Builder.

---

Uso:

```java
Usuario usuario =
        Usuario.builder()
        .nome("João")
        .email("joao@email.com")
        .build();
```

---

# Builder em DTOs

Muito utilizado para criar respostas da API.

Exemplo:

```java
@Builder
public record UsuarioResponseDTO(

    Long id,

    String nome,

    String email

){

}
```

Uso:

```java
UsuarioResponseDTO response =
        UsuarioResponseDTO.builder()
        .id(1L)
        .nome("João")
        .email("email@email.com")
        .build();
```

---

# Builder x Construtor

## Construtor

Melhor quando:

- Poucos atributos.
- Todos são obrigatórios.
- Objeto simples.

Exemplo:

```java
new Produto(
    id,
    nome
);
```

---

## Builder

Melhor quando:

- Muitos atributos.
- Existem campos opcionais.
- O objeto é complexo.

Exemplo:

```java
Produto.builder()
.nome()
.preco()
.categoria()
.build();
```

---

# Builder e objetos imutáveis

Builder combina muito com objetos imutáveis.

Exemplo:

```java
public class Usuario {


    private final String nome;

    private final String email;

}
```

Depois de criado:

```text
Objeto

↓

Não pode ser alterado
```

Benefícios:

- Menos erros.
- Código mais seguro.
- Melhor para concorrência.

---

# Builder no Spring Boot

O Spring utiliza ideias semelhantes em alguns locais.

Exemplo:

Criadores de objetos:

```java
ResponseEntity
```

Exemplo:

```java
return ResponseEntity
        .status(HttpStatus.CREATED)
        .body(usuario);
```

A construção é feita passo a passo.

---

# Builder no projeto analise-dados

Exemplo:

Criando resposta de uma análise:

```java
AnaliseResponseDTO response =
        AnaliseResponseDTO.builder()
        .arquivo("dados.csv")
        .quantidadeRegistros(1000)
        .status("CONCLUIDO")
        .build();
```

Benefícios:

- Código mais legível.
- Fácil adicionar novos campos.
- Evita construtores gigantes.

---

# Builder e DTO x Entity

É comum utilizar Builder em:

- DTOs.
- Objetos de resposta.
- Objetos de domínio.

Exemplo:

```text
Entity

↓

Mapper

↓

DTO Builder

↓

Response
```

---

# Quando utilizar Builder?

Utilize quando:

- Classe possui muitos atributos.
- Existem muitos campos opcionais.
- A criação precisa ser legível.
- Quer evitar construtores extensos.

---

# Quando NÃO utilizar?

Evite quando:

- Classe possui poucos campos.
- O objeto é simples.
- O construtor já é claro.

Exemplo:

```java
new Nome("João");
```

Não precisa de Builder.

---

# Erros comuns

- Usar Builder em todas as classes.
- Criar objetos simples com muita complexidade.
- Permitir criar objetos inválidos.
- Ignorar validações necessárias.

---

# Boas práticas

- Usar Builder para objetos complexos.
- Manter nomes claros nos métodos.
- Validar dados antes de criar o objeto.
- Utilizar junto com objetos imutáveis.
- Aproveitar Lombok quando fizer sentido.

---

# Cola rápida

### Builder

Construção de objetos passo a passo.

---

Antes:

```java
new Usuario(
a,
b,
c,
d,
e
);
```

Depois:

```java
Usuario.builder()
.nome()
.email()
.build();
```

---

Muito utilizado em:

```text
DTOs

Responses

Objetos complexos
```

---

# Resumo

Builder é um padrão criacional que facilita a criação de objetos complexos de forma organizada e legível.

No desenvolvimento Java com Spring Boot, ele aparece frequentemente através do Lombok com a anotação `@Builder`, sendo muito utilizado em DTOs, respostas de APIs e objetos que possuem muitos atributos.