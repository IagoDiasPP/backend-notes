# Dockerfile

**Objetivo:** Entender como criar uma imagem Docker da própria aplicação e executar uma aplicação Spring Boot dentro de um container.

---

# O que é um Dockerfile?

Dockerfile é um arquivo utilizado para definir como uma imagem Docker será criada.

Ele contém instruções para:

- Escolher uma imagem base.
- Copiar arquivos da aplicação.
- Instalar dependências.
- Executar comandos.
- Definir como o container será iniciado.

Exemplo:

```text
Código Java

      ↓

Dockerfile

      ↓

Imagem Docker

      ↓

Container executando
```

---

# Quando utilizar?

Utilize Dockerfile quando quiser:

- Containerizar sua aplicação.
- Criar uma imagem própria.
- Facilitar deploy.
- Padronizar execução do projeto.

Exemplo:

```text
Antes:

Servidor precisa instalar Java


Depois:

Servidor executa o container
```

---

# Estrutura do projeto

Exemplo:

```text
minha-api

├── src

├── pom.xml

├── Dockerfile

└── docker-compose.yml
```

---

# Exemplo básico para Spring Boot

Dockerfile:

```dockerfile
FROM eclipse-temurin:17-jdk

WORKDIR /app

COPY target/app.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java","-jar","app.jar"]
```

---

# Explicando cada instrução

## FROM

Define a imagem base.

Exemplo:

```dockerfile
FROM eclipse-temurin:17-jdk
```

Significa:

```text
Utilizar Java 17
```

---

## WORKDIR

Define o diretório de trabalho dentro do container.

Exemplo:

```dockerfile
WORKDIR /app
```

Tudo será executado dentro de:

```text
/app
```

---

## COPY

Copia arquivos da máquina para o container.

Exemplo:

```dockerfile
COPY target/app.jar app.jar
```

Copia:

```text
Computador

target/app.jar


        ↓


Container

/app/app.jar
```

---

## EXPOSE

Informa qual porta a aplicação utiliza.

Exemplo:

```dockerfile
EXPOSE 8080
```

Importante:

Ele não publica a porta sozinho.

A publicação é feita no Docker Compose ou no comando:

```bash
-p
```

---

## ENTRYPOINT

Define o comando executado quando o container inicia.

Exemplo:

```dockerfile
ENTRYPOINT ["java","-jar","app.jar"]
```

Executa:

```bash
java -jar app.jar
```

---

# Criando a imagem

Primeiro gerar o arquivo `.jar`:

Maven:

```bash
mvn clean package
```

Depois criar a imagem:

```bash
docker build -t minha-api .
```

Explicação:

```text
-t

define o nome da imagem


.

usa o Dockerfile da pasta atual
```

---

# Listando imagens

```bash
docker images
```

Exemplo:

```text
REPOSITORY

minha-api
```

---

# Executando a aplicação

Criar container:

```bash
docker run -p 8080:8080 minha-api
```

Fluxo:

```text
localhost:8080

        ↓

Container Spring Boot

        ↓

Aplicação Java
```

---

# Dockerfile com Maven

Uma abordagem comum é usar uma imagem para compilar e outra para executar.

Exemplo:

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY . .

RUN mvn clean package


FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

ENTRYPOINT ["java","-jar","app.jar"]
```

---

# Multi-stage build

O exemplo acima utiliza:

```text
Stage 1

Compilação


        ↓


Stage 2

Execução
```

Vantagens:

- Imagem final menor.
- Não leva Maven para produção.
- Mais seguro.

---

# Dockerfile x Docker Compose

Eles possuem funções diferentes.

## Dockerfile

Cria a imagem da aplicação.

Exemplo:

```text
Minha API Java

        ↓

Imagem Docker
```

---

## Docker Compose

Gerencia vários containers.

Exemplo:

```text
API Spring Boot

        +

MySQL

        +

Redis
```

---

# Exemplo com Spring Boot + Banco

Estrutura:

```text
docker-compose.yml

services:

  api:
    image: minha-api

  db:
    image: mysql:8
```

Resultado:

```text
Container API

        ↓

Container MySQL
```

---

# Erros comuns

- Esquecer de gerar o `.jar`.
- Usar versão errada do Java.
- Copiar caminho errado no COPY.
- Expor porta diferente da aplicação.
- Criar imagens gigantes sem necessidade.

---

# Boas práticas

- Utilizar imagens oficiais.
- Fixar versões.
- Utilizar multi-stage build.
- Não colocar senhas no Dockerfile.
- Utilizar variáveis de ambiente.
- Manter o Dockerfile simples.

---

# Resumo

Dockerfile transforma uma aplicação em uma imagem Docker.

Fluxo:

```text
Projeto Spring Boot

        ↓

mvn package

        ↓

Docker build

        ↓

Imagem Docker

        ↓

Container executando API
```

Dockerfile + Docker Compose permitem criar ambientes completos e próximos de um cenário profissional.