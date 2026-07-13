# Configuração de Banco com Spring Boot

**Objetivo:** Entender como configurar uma aplicação Spring Boot para se conectar a um banco de dados utilizando JPA, Hibernate e variáveis de ambiente.

---

## O que é?

A configuração de banco em uma aplicação Spring Boot define como a aplicação irá se comunicar com o banco de dados.

O fluxo é:

```text
Spring Boot

      ↓

Spring Data JPA

      ↓

Hibernate

      ↓

JDBC Driver

      ↓

Banco de Dados
```

---

# Dependências necessárias

Para utilizar banco relacional:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

Também é necessário o driver do banco.

Exemplo MySQL:

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
</dependency>
```

---

# Configuração no application.yml

Exemplo utilizando MySQL:

```yaml
spring:

  datasource:
    url: jdbc:mysql://localhost:3306/meubanco
    username: root
    password: senha

  jpa:
    hibernate:
      ddl-auto: update

    show-sql: true
```

---

# Explicação das propriedades

## datasource.url

Define o endereço do banco.

Exemplo:

```yaml
url: jdbc:mysql://localhost:3306/meubanco
```

Estrutura:

```text
jdbc:mysql://

localhost

:

porta

/

nome-do-banco
```

---

## username

Usuário utilizado para acessar o banco.

Exemplo:

```yaml
username: root
```

---

## password

Senha do banco.

Em projetos reais:

```yaml
password: ${DATABASE_PASSWORD}
```

---

# Configuração utilizando variáveis de ambiente

Arquivo:

```yaml
spring:

  datasource:
    url: ${DATABASE_URL}
    username: ${DATABASE_USERNAME}
    password: ${DATABASE_PASSWORD}
```

Arquivo `.env`:

```env
DATABASE_URL=jdbc:mysql://localhost:3306/app

DATABASE_USERNAME=root

DATABASE_PASSWORD=123456
```

---

# Porta do banco e Docker

Quando utilizamos Docker:

```yaml
ports:
  - "3308:3306"
```

Significa:

```text
Computador

porta 3308

      ↓

Container

porta 3306
```

Então a aplicação usa:

```yaml
url: jdbc:mysql://localhost:3308/app
```

Não usa a porta interna do container.

---

# JPA e Hibernate

Configuração comum:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update

    show-sql: true
```

---

## show-sql

Mostra os comandos SQL gerados:

```yaml
show-sql: true
```

Exemplo:

```sql
select * from aluno;
```

---

## ddl-auto

Define como o Hibernate trata as tabelas.

```text
create

Cria tabelas novamente.


update

Atualiza estrutura automaticamente.


validate

Apenas verifica.


none

Não altera.
```

Em projetos reais com Flyway:

```yaml
ddl-auto: validate
```

---

# Exemplo completo com MySQL

```yaml
spring:

  datasource:
    url: jdbc:mysql://localhost:3308/analise_dados
    username: ${DATABASE_USERNAME}
    password: ${DATABASE_PASSWORD}

  jpa:
    hibernate:
      ddl-auto: validate

    show-sql: true
```

---

# Erros comuns

- Usar a porta errada do banco.
- Confundir porta do container com porta local.
- Esquecer de iniciar o container Docker.
- Colocar senha diretamente no GitHub.
- Nome do banco diferente da configuração.
- Driver JDBC ausente.

---

# Boas práticas

- Utilizar variáveis de ambiente.
- Utilizar migrations em projetos reais.
- Separar configuração de desenvolvimento e produção.
- Não expor credenciais.
- Utilizar nomes claros para bancos e usuários.

---

# Resumo

A conexão de um projeto Spring Boot com banco depende de:

```text
Dependência JPA

        +

Driver JDBC

        +

application.yml

        +

Variáveis de ambiente

        +

Banco disponível
```

Uma configuração correta permite que a aplicação utilize entidades, repositories e serviços para persistir dados de forma segura e organizada.