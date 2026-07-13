# Introdução ao Spring Boot

**Objetivo:** Entender o que é o Spring Boot, quais problemas ele resolve e por que ele é o framework mais utilizado para desenvolvimento de APIs Java.

---

# O que é?

Spring Boot é um framework baseado no Spring Framework que simplifica o desenvolvimento de aplicações Java.

Seu principal objetivo é reduzir configurações e permitir que o desenvolvedor foque na lógica de negócio.

---

# Principais vantagens

- Configuração automática (Auto Configuration).
- Servidor embutido (Tomcat).
- Grande integração com outras tecnologias.
- Desenvolvimento rápido de APIs REST.
- Fácil integração com banco de dados.
- Grande adoção pelo mercado.

---

# Como funciona?

Uma aplicação Spring Boot normalmente é organizada em camadas.

```text
Controller

↓

Service

↓

Repository

↓

Banco de Dados
```

Cada camada possui uma responsabilidade específica.

---

# Estrutura básica de um projeto

```text
src
└── main
    ├── java
    │   └── com.seuprojeto
    │       ├── controller
    │       ├── service
    │       ├── repository
    │       ├── model
    │       ├── dto
    │       ├── mapper
    │       ├── config
    │       └── exception
    │
    └── resources
        ├── application.properties
        └── static
```

Essa estrutura pode variar, mas segue um padrão utilizado na maioria dos projetos.

---

# Fluxo de uma requisição

Quando um cliente faz uma requisição, ela percorre as camadas da aplicação.

```text
Cliente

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

---

# Dependência principal

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Ela adiciona os recursos necessários para criação de APIs REST.

---

# Cola rápida

### Spring Boot

Framework para desenvolvimento de aplicações Java.

---

### Starter

Conjunto de dependências prontas.

Exemplo:

```text
spring-boot-starter-web
```

---

### Tomcat

Servidor embutido utilizado para executar a aplicação.

---

### Controller

Recebe as requisições HTTP.

---

### Service

Contém as regras de negócio.

---

### Repository

Realiza o acesso ao banco de dados.

---

# Erros comuns

- Colocar regras de negócio no Controller.
- Acessar o Repository diretamente pelo Controller.
- Misturar responsabilidades entre as camadas.
- Criar projetos sem organização em pacotes.

---

# Boas práticas

- Separar a aplicação em camadas.
- Manter Controllers simples.
- Centralizar regras de negócio nos Services.
- Utilizar Repositories apenas para acesso aos dados.
- Organizar os pacotes de forma consistente.

---

# Resumo

Spring Boot simplifica o desenvolvimento de aplicações Java e fornece uma estrutura organizada para construção de APIs REST.

Fluxo da aplicação:

```text
Cliente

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

É atualmente o framework mais utilizado para desenvolvimento Backend com Java.