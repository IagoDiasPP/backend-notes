# Principais Comandos Docker

**Objetivo:** Reunir os principais comandos Docker utilizados no dia a dia para criar, gerenciar e limpar ambientes.

---

# Informações do Docker

Verificar versão instalada:

```bash
docker --version
```

Ver informações completas:

```bash
docker info
```

---

# Imagens

## Listar imagens

```bash
docker images
```

ou:

```bash
docker image ls
```

---

## Baixar uma imagem

```bash
docker pull nome-da-imagem
```

Exemplo:

```bash
docker pull mysql:8
```

---

## Remover uma imagem

```bash
docker rmi nome-da-imagem
```

Exemplo:

```bash
docker rmi mysql:8
```

---

## Remover imagens não utilizadas

```bash
docker image prune
```

Remover todas as imagens não utilizadas:

```bash
docker image prune -a
```

---

# Containers

## Listar containers ativos

```bash
docker ps
```

---

## Listar todos os containers

Incluindo parados:

```bash
docker ps -a
```

---

## Criar e executar container

```bash
docker run nome-da-imagem
```

Exemplo:

```bash
docker run mysql:8
```

---

## Executar container em segundo plano

Utiliza:

```bash
-d
```

Exemplo:

```bash
docker run -d mysql:8
```

---

## Definir nome do container

```bash
--name
```

Exemplo:

```bash
docker run --name banco mysql:8
```

---

## Mapear portas

Formato:

```bash
-p porta-local:porta-container
```

Exemplo:

```bash
docker run -p 3308:3306 mysql:8
```

---

## Iniciar container

```bash
docker start nome-container
```

---

## Parar container

```bash
docker stop nome-container
```

---

## Reiniciar container

```bash
docker restart nome-container
```

---

## Remover container

Container parado:

```bash
docker rm nome-container
```

Forçando remoção:

```bash
docker rm -f nome-container
```

---

# Logs

Ver logs:

```bash
docker logs nome-container
```

Acompanhar logs:

```bash
docker logs -f nome-container
```

Exemplo:

```bash
docker logs -f mysql-dev
```

---

# Executar comandos dentro do container

Entrar no container:

```bash
docker exec -it nome-container bash
```

Exemplo:

```bash
docker exec -it mysql-dev bash
```

---

# Volumes

Listar volumes:

```bash
docker volume ls
```

---

Remover volume:

```bash
docker volume rm nome-volume
```

---

Remover volumes não utilizados:

```bash
docker volume prune
```

---

# Limpeza do Docker

## Limpar containers parados

```bash
docker container prune
```

---

## Limpar recursos não utilizados

```bash
docker system prune
```

Remove:

- Containers parados.
- Redes não utilizadas.
- Imagens sem uso.

---

## Limpeza completa

```bash
docker system prune -a
```

Remove também:

- Imagens não utilizadas.

---

## Atenção com volumes

O comando:

```bash
docker system prune --volumes
```

também remove volumes.

Volumes podem conter dados importantes.

Exemplo:

```text
Banco MySQL

        ↓

Volume

        ↓

Dados persistidos
```

Remover volumes pode apagar dados.

---

# Ver uso de espaço

```bash
docker system df
```

Mostra:

- Imagens.
- Containers.
- Volumes.
- Espaço utilizado.

---

# Copiar arquivos

Copiar arquivo para container:

```bash
docker cp arquivo.txt container:/caminho
```

Copiar arquivo do container:

```bash
docker cp container:/caminho arquivo.txt
```

---

# Comandos úteis no dia a dia

Ver containers rodando:

```bash
docker ps
```

Ver logs:

```bash
docker logs -f nome-container
```

Reiniciar serviço:

```bash
docker restart nome-container
```

Parar tudo:

```bash
docker stop $(docker ps -q)
```

Remover containers parados:

```bash
docker container prune
```

---

# Erros comuns

- Usar `docker system prune` sem entender o que será removido.
- Apagar volumes com dados importantes.
- Não verificar containers existentes antes de criar novos.
- Esquecer que containers e imagens são coisas diferentes.

---

# Boas práticas

- Verificar antes de remover recursos.
- Usar nomes claros nos containers.
- Manter imagens com versões definidas.
- Utilizar Docker Compose para projetos completos.
- Fazer limpeza periódica do ambiente.

---

# Resumo

Comandos mais utilizados:

```bash
docker ps

docker images

docker logs

docker start

docker stop

docker restart

docker rm

docker compose up -d

docker compose down
```

Esses comandos cobrem a maior parte das tarefas de gerenciamento Docker no desenvolvimento backend.