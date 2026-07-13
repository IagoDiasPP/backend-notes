# Docker Compose

**Objetivo:** Entender como utilizar Docker Compose para gerenciar múltiplos containers e configurar ambientes completos de aplicação.

---

# O que é?

Docker Compose é uma ferramenta utilizada para definir e executar múltiplos containers através de um único arquivo de configuração.

O arquivo padrão é:

```text
docker-compose.yml
```

Ele permite configurar:

- Containers.
- Imagens.
- Portas.
- Volumes.
- Redes.
- Variáveis de ambiente.

---

# Quando utilizar?

Utilize Docker Compose quando uma aplicação depender de vários serviços.

Exemplos:

```text
Spring Boot API

        +

MySQL

        +

Redis
```

ou:

```text
Frontend

        +

Backend

        +

Banco de Dados
```

Sem Compose seria necessário criar e configurar cada container manualmente.

---

# Estrutura básica

Exemplo:

```yaml
services:

  db:
    image: mysql:8
```

O bloco:

```yaml
services:
```

define os containers que serão criados.

---

# Exemplo completo MySQL

```yaml
services:

  db:
    image: mysql:8

    container_name: meu-mysql

    restart: always

    environment:
      MYSQL_ROOT_PASSWORD: senha
      MYSQL_DATABASE: app

    ports:
      - "3308:3306"
```

---

# Explicando cada configuração

## image

Define qual imagem será utilizada.

Exemplo:

```yaml
image: mysql:8
```

O Docker busca essa imagem no Docker Hub.

---

## container_name

Define o nome do container.

Exemplo:

```yaml
container_name: analise-dados-db
```

Facilita comandos:

```bash
docker logs analise-dados-db
```

---

## restart

Define o comportamento após falhas.

Exemplo:

```yaml
restart: always
```

O container reinicia automaticamente.

---

## environment

Define variáveis de ambiente.

Exemplo:

```yaml
environment:

  MYSQL_ROOT_PASSWORD: senha

  MYSQL_DATABASE: app
```

É equivalente ao:

```bash
-e
```

do comando `docker run`.

---

## ports

Mapeia portas.

Formato:

```yaml
porta-local:porta-container
```

Exemplo:

```yaml
ports:

  - "3308:3306"
```

Significa:

```text
Computador

localhost:3308

        ↓

Container

3306
```

---

# Volumes

Volumes permitem persistir dados.

Sem volume:

```text
Container apagado

        ↓

Dados perdidos
```

Com volume:

```text
Container apagado

        ↓

Dados continuam salvos
```

Exemplo:

```yaml
volumes:

  - mysql-data:/var/lib/mysql
```

---

# Exemplo com volume completo

```yaml
services:

  db:

    image: mysql:8

    container_name: mysql-db

    environment:

      MYSQL_ROOT_PASSWORD: senha

      MYSQL_DATABASE: app

    ports:

      - "3308:3306"

    volumes:

      - mysql-data:/var/lib/mysql


volumes:

  mysql-data:
```

---

# Comandos Docker Compose

## Subir serviços

```bash
docker compose up
```

Executa mostrando logs no terminal.

---

## Subir em segundo plano

```bash
docker compose up -d
```

O:

```text
-d
```

significa:

```text
detached
```

Executa em segundo plano.

---

## Ver serviços ativos

```bash
docker compose ps
```

---

## Ver logs

Todos os serviços:

```bash
docker compose logs
```

Serviço específico:

```bash
docker compose logs db
```

Acompanhar:

```bash
docker compose logs -f db
```

---

## Parar serviços

```bash
docker compose stop
```

Apenas pausa os containers.

---

## Remover serviços

```bash
docker compose down
```

Remove:

- Containers.
- Rede criada pelo Compose.

Mantém:

- Imagens.
- Volumes.

---

## Remover incluindo volumes

```bash
docker compose down -v
```

Remove também:

- Volumes.
- Dados persistidos.

Atenção:

Em bancos de dados isso pode apagar informações.

---

# Exemplo em projetos Spring Boot

Estrutura:

```text
Projeto

├── src

├── pom.xml

├── application.yml

└── docker-compose.yml
```

Fluxo:

```text
docker compose up -d

        ↓

MySQL inicia

        ↓

Spring Boot conecta

        ↓

API funcionando
```

---

# Variáveis externas

Evite:

```yaml
MYSQL_PASSWORD: 123456
```

Melhor:

```yaml
MYSQL_PASSWORD: ${DATABASE_PASSWORD}
```

Arquivo `.env`:

```env
DATABASE_PASSWORD=123456
```

---

# Erros comuns

- Usar a porta errada.
- Esquecer de criar volumes.
- Apagar dados usando `down -v`.
- Colocar senhas diretamente no arquivo.
- Criar vários containers iguais sem perceber.

---

# Boas práticas

- Utilizar volumes para bancos.
- Utilizar variáveis de ambiente.
- Definir versões das imagens.
- Criar nomes claros para containers.
- Documentar como iniciar o ambiente.

---

# Resumo

Docker Compose permite criar ambientes completos utilizando um único arquivo.

Fluxo:

```text
docker-compose.yml

        ↓

docker compose up -d

        ↓

Containers criados

        ↓

Aplicação funcionando
```

Principais comandos:

```bash
docker compose up -d

docker compose ps

docker compose logs

docker compose down

docker compose down -v
```

Docker Compose é uma ferramenta essencial para projetos backend modernos.