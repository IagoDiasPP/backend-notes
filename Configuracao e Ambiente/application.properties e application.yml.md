# application.properties e application.yml

**Objetivo:** Entender como o Spring Boot utiliza arquivos de configuração para definir propriedades da aplicação.

---

## O que é?

Os arquivos `application.properties` e `application.yml` são utilizados pelo Spring Boot para armazenar configurações da aplicação.

Eles permitem configurar:

- Banco de dados.
- Porta da aplicação.
- JPA/Hibernate.
- Logs.
- Segurança.
- Variáveis utilizadas pelo sistema.

Local padrão:

```text
src/main/resources
```

---

# application.properties

Utiliza o formato:

```properties
chave=valor
```

Exemplo:

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/meubanco

spring.datasource.username=root

spring.datasource.password=123456
```

---

# application.yml

Utiliza uma estrutura em formato YAML.

Exemplo:

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/meubanco
    username: root
    password: 123456
```

---

# Diferença entre properties e yml

Os dois possuem a mesma função.

## Properties

Vantagens:

- Mais simples.
- Fácil de entender.

Exemplo:

```properties
jwt.secret=chave-secreta
```

---

## YAML

Vantagens:

- Melhor organização.
- Mais utilizado em projetos Spring Boot modernos.

Exemplo:

```yaml
jwt:
  secret: chave-secreta
```

---

# Configurações comuns em Spring Boot

## Porta da aplicação

```yaml
server:
  port: 8080
```

---

## Banco de dados

Exemplo MySQL:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/app
    username: root
    password: senha
```

---

## JPA/Hibernate

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update

    show-sql: true
```

---

## JWT

Exemplo:

```yaml
jwt:
  secret: minha-chave
  expiration: 86400000
```

---

# Não colocar informações sensíveis diretamente

Evite:

```yaml
spring:
  datasource:
    password: 123456
```

O problema:

- A senha fica exposta.
- Pode ser enviada para o GitHub.
- Dificulta ambientes diferentes.

O recomendado:

```yaml
spring:
  datasource:
    password: ${DATABASE_PASSWORD}
```

O valor será buscado de uma variável de ambiente.

---

# Ordem de prioridade

O Spring Boot pode buscar configurações de diferentes lugares.

Exemplo:

```text
Variável de ambiente

        ↓

application.yml

        ↓

valor padrão da aplicação
```

Valores externos normalmente têm prioridade.

---

# Erros comuns

- Colocar senha diretamente no arquivo.
- Usar indentação errada no YAML.
- Criar propriedades com nomes incorretos.
- Não separar configurações de desenvolvimento e produção.
- Enviar arquivos com dados sensíveis para o GitHub.

---

# Boas práticas

- Utilizar `application.yml` para projetos maiores.
- Usar variáveis de ambiente para informações sensíveis.
- Organizar propriedades por contexto.
- Manter configurações fora do código.
- Criar arquivos específicos para cada ambiente quando necessário.

---

# Resumo

Os arquivos `application.properties` e `application.yml` centralizam as configurações da aplicação Spring Boot.

Eles permitem configurar banco, segurança, servidor e outros componentes sem alterar o código Java.

Em projetos profissionais, informações sensíveis devem ser carregadas através de variáveis de ambiente.