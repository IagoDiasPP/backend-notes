# Dependências

**Objetivo:** Entender como o Maven gerencia bibliotecas externas, como adicionar dependências em um projeto e como controlar versões e conflitos.

---

# O que são?

Dependências são bibliotecas externas que um projeto utiliza para adicionar funcionalidades sem precisar implementar tudo do zero.

Exemplos:

- Spring Boot.
- Hibernate.
- JUnit.
- Lombok.
- MapStruct.
- Jackson.

O Maven é responsável por:

- Baixar as bibliotecas.
- Gerenciar versões.
- Resolver dependências necessárias.
- Adicionar ao classpath da aplicação.

Fluxo:

```text
pom.xml

↓

Maven identifica dependências

↓

Baixa bibliotecas

↓

Projeto utiliza recursos
```

---

# Por que utilizar?

Sem um gerenciador de dependências, seria necessário:

- Baixar arquivos `.jar` manualmente.
- Configurar caminhos.
- Controlar versões.
- Resolver dependências entre bibliotecas.

Com Maven:

```xml
<dependency>

    Biblioteca desejada

</dependency>
```

O Maven faz o restante.

---

# Estrutura de uma dependência

Uma dependência Maven possui principalmente:

```xml
<dependency>

    <groupId>
        grupo
    </groupId>


    <artifactId>
        biblioteca
    </artifactId>


    <version>
        versão
    </version>

</dependency>
```

---

# groupId

Identifica o grupo responsável pela biblioteca.

Exemplo:

```xml
<groupId>
org.springframework.boot
</groupId>
```

---

# artifactId

Identifica a biblioteca.

Exemplo:

```xml
<artifactId>
spring-boot-starter-web
</artifactId>
```

---

# version

Define a versão utilizada.

Exemplo:

```xml
<version>
3.5.6
</version>
```

Quando o Spring Boot gerencia a versão, normalmente não é necessário informar.

---

# Exemplo completo

```xml
<dependency>

    <groupId>
        org.springframework.boot
    </groupId>


    <artifactId>
        spring-boot-starter-web
    </artifactId>

</dependency>
```

---

# Dependências no Spring Boot

O Spring Boot utiliza os chamados:

```text
Starters
```

Eles agrupam várias dependências relacionadas.

---

# Spring Web

Para criar APIs REST:

```xml
<dependency>

    <groupId>
        org.springframework.boot
    </groupId>

    <artifactId>
        spring-boot-starter-web
    </artifactId>

</dependency>
```

Inclui:

- Spring MVC.
- Tomcat.
- Jackson JSON.

---

# Spring Data JPA

Para persistência:

```xml
<dependency>

    <groupId>
        org.springframework.boot
    </groupId>

    <artifactId>
        spring-boot-starter-data-jpa
    </artifactId>

</dependency>
```

Inclui:

- Hibernate.
- JPA.
- Spring Data.

---

# Validation

Para validação de dados:

```xml
<dependency>

    <groupId>
        org.springframework.boot
    </groupId>

    <artifactId>
        spring-boot-starter-validation
    </artifactId>

</dependency>
```

Permite:

```java
@NotBlank

@NotNull

@Email
```

---

# Spring Security

Para autenticação e autorização:

```xml
<dependency>

    <groupId>
        org.springframework.boot
    </groupId>

    <artifactId>
        spring-boot-starter-security
    </artifactId>

</dependency>
```

---

# Lombok

Reduz código repetitivo:

```xml
<dependency>

    <groupId>
        org.projectlombok
    </groupId>

    <artifactId>
        lombok
    </artifactId>

</dependency>
```

Exemplo:

```java
@Getter
@Setter
@RequiredArgsConstructor
```

---

# Dependência de teste

O Spring Boot já fornece ferramentas de teste:

```xml
<dependency>

    <groupId>
        org.springframework.boot
    </groupId>

    <artifactId>
        spring-boot-starter-test
    </artifactId>

    <scope>
        test
    </scope>

</dependency>
```

Inclui:

- JUnit.
- Mockito.
- Spring Test.

---

# Scope

O `scope` define quando a dependência será utilizada.

---

# Compile

Padrão.

Disponível em:

- Compilação.
- Execução.
- Testes.

Exemplo:

```xml
<scope>
compile
</scope>
```

---

# Test

Usada apenas nos testes.

Exemplo:

```xml
<scope>
test
</scope>
```

Exemplo:

```xml
spring-boot-starter-test
```

---

# Runtime

Necessária apenas durante execução.

Exemplo:

Driver do banco:

```xml
<scope>
runtime
</scope>
```

---

# Dependências transitivas

Uma dependência pode trazer outras automaticamente.

Exemplo:

Adicionar:

```xml
spring-boot-starter-web
```

Também adiciona:

```text
Spring MVC

Jackson

Tomcat
```

Fluxo:

```text
Dependência principal

↓

Dependências internas

↓

Projeto completo
```

---

# Gerenciamento de versões

O Spring Boot utiliza:

```text
Dependency Management
```

Isso permite:

```xml
<dependency>

    spring-boot-starter-web

</dependency>
```

Sem informar:

```xml
<version>
```

O Spring define uma versão compatível.

---

# Visualizando dependências

Para ver todas as dependências:

```bash
mvn dependency:tree
```

Exemplo:

```text
spring-boot-starter-web

├── spring-web

├── jackson

└── tomcat
```

---

# Removendo dependências

Dependências não utilizadas devem ser removidas.

Motivos:

- Reduz tamanho do projeto.
- Evita conflitos.
- Melhora manutenção.

---

# Dependências no projeto analise-dados

Exemplo de organização:

```text
Spring Web

↓

Criar API REST


Spring Data JPA

↓

Banco de dados


Validation

↓

Validar DTOs


Security

↓

Autenticação


Test

↓

Testes unitários
```

---

# Cola rápida

### Dependência

Biblioteca externa utilizada pelo projeto.

---

### Maven faz:

- Baixar.
- Atualizar.
- Resolver conflitos.

---

### Principais tags:

```xml
groupId

artifactId

version

scope
```

---

### Scope comuns:

```text
compile

test

runtime
```

---

# Quando utilizar?

Sempre que o projeto precisar de uma funcionalidade já existente.

Exemplo:

Precisa criar API REST:

```text
Adicionar Spring Web
```

Precisa autenticação:

```text
Adicionar Spring Security
```

---

# Erros comuns

- Adicionar bibliotecas sem necessidade.
- Misturar versões incompatíveis.
- Informar versões manualmente sem necessidade.
- Não verificar dependências transitivas.
- Ignorar conflitos.

---

# Boas práticas

- Usar starters quando disponíveis.
- Manter poucas dependências.
- Preferir versões gerenciadas pelo Spring Boot.
- Remover dependências não utilizadas.
- Verificar conflitos com `dependency:tree`.

---

# Resumo

Dependências permitem adicionar funcionalidades ao projeto sem criar tudo do zero.

Fluxo:

```text
pom.xml

↓

Dependências Maven

↓

Bibliotecas baixadas

↓

Código utiliza recursos
```

Um bom gerenciamento de dependências mantém o projeto organizado, seguro e fácil de evoluir.