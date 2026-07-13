# Docker no Deploy

**Objetivo:** Entender como o Docker é utilizado no processo de deploy, criando ambientes padronizados e facilitando a execução de aplicações Spring Boot em diferentes servidores.

---

# O que é?

Docker é uma plataforma utilizada para criar, distribuir e executar aplicações dentro de containers.

Um container reúne:

- Aplicação.
- Dependências.
- Configurações necessárias para execução.

Fluxo:

```text
Aplicação Spring Boot

↓

Docker Image

↓

Container

↓

Servidor
```

---

# Por que utilizar Docker no Deploy?

Sem Docker, cada servidor precisa ser configurado manualmente.

Exemplo:

```text
Servidor

↓

Instalar Java

↓

Configurar versão correta

↓

Instalar dependências

↓

Executar aplicação
```

Com Docker:

```text
Imagem Docker pronta

↓

Container executando
```

---

# Container x Máquina Virtual

Docker não é uma máquina virtual completa.

---

# Máquina Virtual

Possui:

```text
Sistema operacional completo

↓

Aplicação
```

Exemplo:

```text
Windows

↓

Linux Virtual

↓

Java

↓

Aplicação
```

---

# Container

Compartilha o sistema operacional do host.

Possui:

```text
Aplicação

↓

Dependências necessárias
```

Vantagens:

- Mais leve.
- Inicialização rápida.
- Fácil distribuição.

---

# Imagem Docker

Imagem é um modelo utilizado para criar containers.

Exemplo:

```text
Docker Image

↓

Container
```

Uma imagem contém:

- Sistema base.
- Java.
- Aplicação.
- Configurações.

---

# Dockerfile

O Dockerfile define como a imagem será criada.

Exemplo Spring Boot:

```dockerfile
FROM eclipse-temurin:17-jdk

WORKDIR /app

COPY target/api.jar app.jar

EXPOSE 8080

ENTRYPOINT [
    "java",
    "-jar",
    "app.jar"
]
```

---

# Explicando o Dockerfile

## FROM

Define a imagem base.

Exemplo:

```dockerfile
FROM eclipse-temurin:17-jdk
```

Utiliza Java 17.

---

## WORKDIR

Define o diretório de trabalho.

Exemplo:

```dockerfile
WORKDIR /app
```

---

## COPY

Copia arquivos para dentro da imagem.

Exemplo:

```dockerfile
COPY target/api.jar app.jar
```

---

## EXPOSE

Informa a porta utilizada.

Exemplo:

```dockerfile
EXPOSE 8080
```

---

## ENTRYPOINT

Define o comando executado quando o container inicia.

Exemplo:

```dockerfile
ENTRYPOINT [
"java",
"-jar",
"app.jar"
]
```

---

# Criando uma imagem

Primeiro gerar o JAR:

```bash
mvn clean package
```

Depois:

```bash
docker build -t analise-dados-api .
```

Resultado:

```text
Imagem criada

↓

analise-dados-api
```

---

# Executando um container

Com a imagem criada:

```bash
docker run -p 8080:8080 analise-dados-api
```

Fluxo:

```text
Porta do computador

8080

↓

Container

8080

↓

Spring Boot
```

---

# Docker Compose no Deploy

Aplicações reais possuem vários serviços.

Exemplo:

```text
API Spring Boot

↓

PostgreSQL

↓

Redis
```

O Docker Compose gerencia esses containers.

Exemplo:

```yaml
services:

  api:

    image: analise-dados-api

    ports:
      - "8080:8080"


  postgres:

    image: postgres
```

---

# Variáveis de ambiente no Docker

Informações sensíveis devem ser externas.

Exemplo:

```yaml
environment:

  DATABASE_PASSWORD: senha

  JWT_SECRET: segredo
```

No Spring:

```properties
spring.datasource.password=${DATABASE_PASSWORD}
```

---

# Docker no fluxo de deploy

Processo comum:

```text
Código

↓

Maven Build

↓

JAR

↓

Docker Build

↓

Imagem

↓

Docker Registry

↓

Servidor

↓

Container executando
```

---

# Docker Registry

É onde imagens Docker são armazenadas.

Exemplos:

- Docker Hub.
- GitHub Container Registry.
- Registries privados.

Fluxo:

```text
Imagem local

↓

Push

↓

Registry

↓

Servidor baixa imagem
```

---

# Exemplo no projeto analise-dados

Fluxo profissional:

```text
GitHub

↓

GitHub Actions

↓

mvn clean package

↓

docker build

↓

Imagem Docker

↓

Docker Hub

↓

Railway/Render/VPS

↓

API online
```

---

# Boas práticas

- Utilizar imagens oficiais.
- Não colocar senhas no Dockerfile.
- Utilizar variáveis de ambiente.
- Criar imagens pequenas.
- Não executar containers como root quando possível.
- Versionar imagens.

---

# Erros comuns

- Copiar código sem gerar novo build.
- Colocar banco dentro da mesma imagem da API.
- Salvar credenciais no Dockerfile.
- Usar imagens desatualizadas.
- Não definir portas corretamente.

---

# Cola rápida

### Docker

Empacota aplicação e ambiente.

---

### Image

Modelo para criar containers.

---

### Container

Aplicação executando.

---

### Dockerfile

Define como criar a imagem.

---

### Fluxo:

```text
JAR

↓

Docker Image

↓

Container

↓

Servidor
```

---

# Resumo

Docker facilita o deploy ao garantir que a aplicação execute sempre no mesmo ambiente.

Fluxo:

```text
Código Spring Boot

↓

Imagem Docker

↓

Container

↓

Servidor
```

Utilizar Docker no deploy torna aplicações mais portáveis, previsíveis e fáceis de distribuir em ambientes profissionais.