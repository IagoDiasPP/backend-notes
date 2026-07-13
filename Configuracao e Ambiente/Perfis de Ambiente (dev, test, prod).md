# Perfis de Ambiente (dev, test, prod)

**Objetivo:** Entender como configurar diferentes ambientes em uma aplicação Spring Boot utilizando profiles.

---

## O que são Profiles?

Profiles permitem criar configurações diferentes para cada ambiente da aplicação.

Uma aplicação normalmente possui ambientes como:

```text
Desenvolvimento

        ↓

Testes

        ↓

Produção
```

Cada ambiente pode possuir:

- Banco diferente.
- Configurações diferentes.
- Níveis de log diferentes.
- Variáveis diferentes.

---

# Por que utilizar?

Sem profiles, seria necessário alterar manualmente arquivos toda vez que a aplicação mudasse de ambiente.

Exemplo:

Desenvolvimento:

```yaml
Banco local MySQL
```

Produção:

```yaml
Banco na nuvem
```

Com profiles, cada ambiente possui sua própria configuração.

---

# Estrutura de arquivos

Exemplo:

```text
src/main/resources

application.yml

application-dev.yml

application-test.yml

application-prod.yml
```

---

# Arquivo principal

`application.yml`

Pode conter configurações comuns:

```yaml
spring:
  application:
    name: minha-api
```

---

# Ambiente de desenvolvimento

Arquivo:

```text
application-dev.yml
```

Exemplo:

```yaml
spring:

  datasource:
    url: jdbc:mysql://localhost:3308/app_dev
    username: root
    password: ${DATABASE_PASSWORD}

  jpa:
    hibernate:
      ddl-auto: update

    show-sql: true
```

Características:

- Banco local.
- Logs detalhados.
- Mais facilidade para desenvolvimento.

---

# Ambiente de testes

Arquivo:

```text
application-test.yml
```

Exemplo:

```yaml
spring:

  datasource:
    url: jdbc:h2:mem:testdb

  jpa:
    hibernate:
      ddl-auto: create-drop
```

Características:

- Banco temporário.
- Dados descartados após testes.
- Ideal para testes automatizados.

---

# Ambiente de produção

Arquivo:

```text
application-prod.yml
```

Exemplo:

```yaml
spring:

  datasource:
    url: ${DATABASE_URL}
    username: ${DATABASE_USERNAME}
    password: ${DATABASE_PASSWORD}

  jpa:
    hibernate:
      ddl-auto: validate

```

Características:

- Usa variáveis externas.
- Não expõe informações sensíveis.
- Evita alterações automáticas no banco.

---

# Ativando um Profile

## Pelo application.yml

```yaml
spring:
  profiles:
    active: dev
```

---

## Pelo terminal

Executando a aplicação:

```bash
java -jar app.jar --spring.profiles.active=prod
```

---

## Pela IDE

No IntelliJ:

```
Run Configuration

↓

Environment Variables

↓

SPRING_PROFILES_ACTIVE=dev
```

---

# Exemplo com Docker

No Docker:

```yaml
environment:
  SPRING_PROFILES_ACTIVE: prod
```

O container inicia utilizando:

```text
application-prod.yml
```

---

# Configuração comum x específica

Boa prática:

Configuração comum:

```text
application.yml
```

Configuração específica:

```text
application-dev.yml

application-test.yml

application-prod.yml
```

Exemplo:

```text
Nome da aplicação

fica no application.yml


Senha do banco

fica no application-prod.yml
```

---

# Erros comuns

- Colocar senha no arquivo de produção.
- Usar `ddl-auto=update` em produção.
- Misturar configurações de ambientes diferentes.
- Não saber qual profile está ativo.
- Versionar arquivos com informações sensíveis.

---

# Boas práticas

- Separar ambientes utilizando profiles.
- Utilizar variáveis de ambiente em produção.
- Usar bancos diferentes para cada ambiente.
- Manter configurações organizadas.
- Definir claramente qual ambiente está ativo.

---

# Resumo

Profiles permitem que a mesma aplicação tenha configurações diferentes dependendo do ambiente.

Fluxo:

```text
application.yml

        +

application-dev.yml

application-test.yml

application-prod.yml

        ↓

Spring Boot escolhe a configuração correta
```

Essa separação é essencial para manter aplicações organizadas, seguras e próximas de um ambiente profissional.