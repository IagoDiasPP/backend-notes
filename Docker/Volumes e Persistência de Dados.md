# Volumes e Persistência de Dados

**Objetivo:** Entender como o Docker armazena dados de forma persistente utilizando volumes e por que eles são importantes para bancos de dados.

---

# O problema dos containers

Containers são ambientes temporários.

Se um container for removido:

```bash
docker rm nome-container
```

Os dados que estavam dentro dele podem ser perdidos.

Exemplo:

```text
Container MySQL

        ↓

Banco criado

        ↓

Container removido

        ↓

Dados perdidos
```

---

# O que é um Volume?

Um volume é uma área de armazenamento gerenciada pelo Docker que fica separada do container.

Ele permite que os dados continuem existindo mesmo se o container for removido.

Fluxo:

```text
Container

        ↓

Volume Docker

        ↓

Dados persistidos
```

---

# Quando utilizar?

Volumes são utilizados principalmente para:

- Bancos de dados.
- Arquivos enviados pelos usuários.
- Dados que precisam sobreviver ao ciclo de vida do container.

Exemplos:

- MySQL.
- PostgreSQL.
- Redis.
- Uploads de arquivos.

---

# Criando um volume

Criar manualmente:

```bash
docker volume create nome-volume
```

Exemplo:

```bash
docker volume create mysql-data
```

---

# Listando volumes

```bash
docker volume ls
```

Exemplo:

```text
DRIVER

local

mysql-data
```

---

# Visualizando informações

```bash
docker volume inspect nome-volume
```

Exemplo:

```bash
docker volume inspect mysql-data
```

Mostra:

- Localização.
- Configurações.
- Uso.

---

# Utilizando volume no Docker Run

Exemplo MySQL:

```bash
docker run \
--name mysql-db \
-e MYSQL_ROOT_PASSWORD=123456 \
-p 3308:3306 \
-v mysql-data:/var/lib/mysql \
-d mysql:8
```

Explicação:

```text
mysql-data

        ↓

Volume criado pelo Docker


/var/lib/mysql

        ↓

Local onde o MySQL salva os dados
```

---

# Volumes no Docker Compose

Exemplo:

```yaml
services:

  db:

    image: mysql:8

    volumes:

      - mysql-data:/var/lib/mysql


volumes:

  mysql-data:
```

O Docker cria e gerencia o volume automaticamente.

---

# Bind Mount

Além dos volumes, existe o Bind Mount.

Ele conecta uma pasta do computador diretamente ao container.

Exemplo:

```yaml
volumes:

  - ./dados:/var/lib/mysql
```

Significa:

```text
Pasta local

./dados

        ↓

Container

/var/lib/mysql
```

---

# Volume x Bind Mount

## Volume

```text
Docker gerencia o armazenamento
```

Vantagens:

- Mais seguro.
- Melhor para produção.
- Melhor desempenho.

---

## Bind Mount

```text
Usuário controla a pasta
```

Vantagens:

- Fácil visualizar arquivos.
- Útil para desenvolvimento.

---

# Exemplo com MySQL

Sem volume:

```text
Container MySQL

        ↓

Banco criado

        ↓

docker compose down

        ↓

Dados podem desaparecer
```

Com volume:

```text
Container MySQL

        ↓

Volume mysql-data

        ↓

Banco permanece salvo
```

---

# Comandos importantes

Ver volumes:

```bash
docker volume ls
```

Remover volume:

```bash
docker volume rm nome-volume
```

Remover volumes não utilizados:

```bash
docker volume prune
```

---

# Atenção com docker compose down

Comando:

```bash
docker compose down
```

Remove:

- Containers.
- Rede.

Mantém:

- Volumes.

---

Comando:

```bash
docker compose down -v
```

Remove:

- Containers.
- Rede.
- Volumes.

Consequência:

```text
Banco de dados apagado
```

---

# Erros comuns

- Usar banco sem volume.
- Apagar volumes sem verificar.
- Confundir volume com container.
- Achar que remover container remove a imagem.
- Não entender onde os dados estão armazenados.

---

# Boas práticas

- Sempre utilizar volumes para bancos.
- Evitar apagar volumes sem necessidade.
- Fazer backup de dados importantes.
- Documentar volumes utilizados.
- Utilizar nomes claros.

---

# Resumo

Volumes permitem que dados sobrevivam ao ciclo de vida dos containers.

Fluxo recomendado:

```text
Container

        ↓

Volume

        ↓

Dados persistentes
```

Em aplicações Spring Boot com bancos como MySQL e PostgreSQL, volumes são essenciais para manter os dados seguros durante o desenvolvimento.