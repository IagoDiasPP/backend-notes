# Docker em Projetos Spring Boot

**Objetivo:** Entender como utilizar Docker junto com aplicações Spring Boot, configurando API, banco de dados e ambiente de desenvolvimento.

---

# Visão geral

Uma aplicação Spring Boot normalmente possui:

```text
Spring Boot API

        +

Banco de Dados

        +

Configuração

        +

Docker
```

O Docker permite criar um ambiente completo sem que cada desenvolvedor precise instalar tudo manualmente.

---

# Estrutura de um projeto

Exemplo:

```text
projeto-api

├── src

├── pom.xml

├── Dockerfile

├── docker-compose.yml

└── application.yml
```

---

# Comunicação entre Spring Boot e Banco

Exemplo:

```text
Spring Boot

localhost:8080


        ↓


MySQL Container

localhost:3308
```

A aplicação utiliza as informações do:

```yaml
application.yml
```

para encontrar o banco.

---

# Exemplo Docker Compose com MySQL

Arquivo:

```yaml
docker-compose.yml
```

```yaml
services:

  db:

    image: mysql:8

    container_name: app-db

    environment:

      MYSQL_DATABASE: app

      MYSQL_USER: user

      MYSQL_PASSWORD: password

      MYSQL_ROOT_PASSWORD: root

    ports:

      - "3308:3306"

    volumes:

      - mysql-data:/var/lib/mysql


volumes:

  mysql-data:
```

---

# Configuração no Spring Boot

Arquivo:

```yaml
application.yml
```

Exemplo:

```yaml
spring:

  datasource:

    url: jdbc:mysql://localhost:3308/app

    username: user

    password: password


  jpa:

    hibernate:

      ddl-auto: update
```

---

# Utilizando variáveis de ambiente

Melhor prática:

```yaml
spring:

  datasource:

    url: ${DATABASE_URL}

    username: ${DATABASE_USERNAME}

    password: ${DATABASE_PASSWORD}
```

Arquivo:

```env
DATABASE_URL=jdbc:mysql://localhost:3308/app

DATABASE_USERNAME=user

DATABASE_PASSWORD=password
```

---

# Subindo o ambiente

Primeiro iniciar o banco:

```bash
docker compose up -d
```

Verificar:

```bash
docker compose ps
```

Resultado esperado:

```text
app-db

running
```

Depois iniciar a aplicação Spring Boot.

---

# Verificando conexão

Quando a aplicação iniciar, procurar nos logs:

```text
HikariPool - Start completed
```

ou:

```text
Started Application
```

Isso indica que a conexão foi criada.

---

# Problemas comuns

## Erro de conexão

Exemplo:

```text
Connection refused
```

Possíveis causas:

- Container não iniciado.
- Porta errada.
- Banco ainda inicializando.
- Usuário ou senha incorretos.

---

## Porta ocupada

Erro:

```text
Port already in use
```

Verificar:

```bash
docker ps
```

ou mudar a porta:

```yaml
ports:

 - "3309:3306"
```

---

## Banco não encontrado

Verificar:

```yaml
MYSQL_DATABASE
```

e:

```yaml
spring.datasource.url
```

Devem possuir o mesmo nome.

---

# Ambiente profissional

Uma estrutura mais próxima de produção:

```text
Usuário

 ↓

Spring Boot Container

 ↓

Banco Container

 ↓

Volume
```

Cada serviço possui seu próprio container.

---

# Benefícios

Com Docker:

- Novo desenvolvedor configura rapidamente.
- Ambiente fica padronizado.
- Banco não precisa ser instalado manualmente.
- Facilita testes.
- Facilita deploy.

---

# Exemplo de documentação no GitHub

Um projeto bem documentado deve possuir:

```markdown
## Como executar

1. Clone o projeto

2. Configure o .env

3. Execute:

docker compose up -d

4. Execute a aplicação Spring Boot
```

---

# Boas práticas

- Nunca colocar senhas reais no repositório.
- Utilizar `.env`.
- Adicionar `.env` no `.gitignore`.
- Usar volumes para bancos.
- Documentar como executar o projeto.
- Fixar versões das imagens.

---

# Resumo

Docker facilita a execução de aplicações Spring Boot criando ambientes completos.

Fluxo:

```text
docker-compose.yml

        ↓

Banco iniciado

        ↓

Spring Boot conectado

        ↓

Aplicação funcionando
```

Para projetos backend publicados no GitHub, Docker aumenta a qualidade e facilita a utilização por outras pessoas.