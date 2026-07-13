# Imagens e Containers

**Objetivo:** Entender a diferença entre imagens e containers e aprender os principais comandos para gerenciar containers Docker.

---

# Imagem (Image)

Uma imagem é um arquivo pronto utilizado como base para criar containers.

Ela contém:

- Sistema operacional base.
- Aplicação.
- Bibliotecas.
- Dependências.
- Configurações necessárias.

Exemplo:

```text
mysql:8
```

É uma imagem que contém o MySQL versão 8.

---

# Container

Um container é uma imagem em execução.

Exemplo:

Imagem:

```text
mysql:8
```

Container criado:

```text
analise-dados-db
```

Podemos ter vários containers utilizando a mesma imagem.

Exemplo:

```text
mysql:8

      ↓

Container banco-dev

      ↓

Container banco-test
```

---

# Baixando imagens

Para baixar uma imagem do Docker Hub:

```bash
docker pull nome-da-imagem
```

Exemplo:

```bash
docker pull mysql:8
```

Listar imagens disponíveis:

```bash
docker images
```

Exemplo:

```text
REPOSITORY   TAG

mysql        8
```

---

# Criando um container

Comando básico:

```bash
docker run nome-da-imagem
```

Exemplo:

```bash
docker run mysql:8
```

Porém, aplicações reais normalmente precisam de configurações adicionais.

---

# Definindo nome do container

Utilizamos:

```bash
--name
```

Exemplo:

```bash
docker run --name meu-mysql mysql:8
```

Agora o container possui um nome definido:

```text
meu-mysql
```

---

# Definindo portas

Containers possuem suas próprias portas internas.

Para acessar pelo computador:

```bash
-p porta-local:porta-container
```

Exemplo MySQL:

```bash
docker run \
--name banco \
-p 3308:3306 \
mysql:8
```

Significado:

```text
Computador

localhost:3308

        ↓

Container

3306
```

---

# Variáveis de ambiente

Muitos containers precisam de configurações iniciais.

Exemplo MySQL:

```bash
docker run \
-e MYSQL_ROOT_PASSWORD=123456 \
mysql:8
```

A opção:

```bash
-e
```

define uma variável de ambiente.

---

# Listando containers

Ver containers em execução:

```bash
docker ps
```

Exemplo:

```text
CONTAINER ID

IMAGE

PORTS

NAMES
```

---

Ver todos os containers:

```bash
docker ps -a
```

Inclui:

- Rodando.
- Parados.

---

# Iniciando um container parado

```bash
docker start nome-container
```

Exemplo:

```bash
docker start meu-mysql
```

---

# Parando um container

```bash
docker stop nome-container
```

Exemplo:

```bash
docker stop meu-mysql
```

---

# Reiniciando um container

```bash
docker restart nome-container
```

---

# Removendo containers

Remover um container parado:

```bash
docker rm nome-container
```

Remover forçando:

```bash
docker rm -f nome-container
```

---

# Visualizando logs

Ver logs:

```bash
docker logs nome-container
```

Acompanhar logs em tempo real:

```bash
docker logs -f nome-container
```

Exemplo:

```bash
docker logs -f analise-dados-db
```

---

# Entrando dentro de um container

Executar comandos dentro do container:

```bash
docker exec -it nome-container bash
```

Exemplo:

```bash
docker exec -it analise-dados-db bash
```

---

# Exemplo completo MySQL

Criando um banco:

```bash
docker run \
--name mysql-dev \
-p 3308:3306 \
-e MYSQL_ROOT_PASSWORD=123456 \
-d mysql:8
```

Explicação:

```text
--name

Define nome


-p

Mapeia porta


-e

Define configuração


-d

Executa em segundo plano
```

---

# Erros comuns

- Confundir porta do container com porta do computador.
- Criar vários containers iguais sem perceber.
- Remover container achando que remove imagem.
- Não verificar logs quando algo falha.

---

# Boas práticas

- Sempre definir nomes claros.
- Fixar versões das imagens.
- Usar `docker ps` para verificar status.
- Usar logs para investigar problemas.
- Preferir Docker Compose em projetos com vários serviços.

---

# Resumo

Imagem é o modelo.

Container é a execução dessa imagem.

Fluxo:

```text
Docker Hub

      ↓

Imagem

      ↓

Container

      ↓

Aplicação rodando
```

Os principais comandos:

```bash
docker pull
docker run
docker ps
docker start
docker stop
docker logs
docker rm
```

São a base para trabalhar com Docker no dia a dia.