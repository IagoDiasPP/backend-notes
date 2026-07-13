# Introdução ao Redis

**Objetivo:** Entender o que é o Redis, como ele funciona, onde é utilizado e por que ele é uma tecnologia importante em aplicações backend modernas.

---

# O que é?

Redis (Remote Dictionary Server) é um banco de dados em memória baseado no modelo chave-valor.

Diferente de bancos relacionais tradicionais, como PostgreSQL e MySQL, o Redis mantém seus dados principalmente na memória RAM, permitindo operações extremamente rápidas.

Exemplo:

```text
Chave

↓

Valor


user:1

↓

Iago
```

---

# Como funciona?

O Redis trabalha armazenando informações através de chaves.

Exemplo:

```text
chave:

usuario:100


valor:

{
    "nome": "Iago",
    "email": "email@email.com"
}
```

A aplicação consulta a chave e recebe o valor armazenado.

Fluxo:

```text
Aplicação

↓

Redis

↓

Valor armazenado
```

---

# Por que é rápido?

O principal motivo da velocidade do Redis é que os dados ficam em memória.

Comparação:

## Banco tradicional

```text
Aplicação

↓

Consulta SQL

↓

Disco

↓

Resultado
```

---

## Redis

```text
Aplicação

↓

Redis

↓

Memória RAM

↓

Resultado
```

O acesso à memória é muito mais rápido que acessar dados persistidos em disco.

---

# Redis x Banco de Dados Relacional

Redis e bancos relacionais possuem objetivos diferentes.

---

# Banco Relacional

Exemplos:

- PostgreSQL.
- MySQL.

Utilizado para:

- Dados permanentes.
- Relacionamentos.
- Transações.
- Informações principais da aplicação.

Exemplo:

```text
Usuário

Produto

Pedido
```

---

# Redis

Utilizado principalmente para:

- Cache.
- Sessões.
- Tokens.
- Dados temporários.
- Filas simples.

Exemplo:

```text
Usuário consultou produto

↓

Guardar resultado no Redis

↓

Próxima consulta vem mais rápida
```

---

# Principais estruturas de dados

Redis não trabalha apenas com texto simples.

Ele possui diferentes estruturas.

---

# String

Armazena valores simples.

Exemplo:

```text
nome = Iago
```

---

# Hash

Armazena objetos.

Exemplo:

```text
usuario:1

nome = Iago

idade = 24
```

---

# List

Lista ordenada de elementos.

Exemplo:

```text
fila de tarefas
```

---

# Set

Conjunto de valores únicos.

Exemplo:

```text
usuarios_online
```

---

# Sorted Set

Conjunto ordenado por pontuação.

Exemplo:

```text
ranking de jogadores
```

---

# Principais utilizações

## Cache de dados

Uso mais comum.

Exemplo:

```text
API consulta banco

↓

Resultado salvo no Redis

↓

Próxima consulta usa Redis
```

---

## Sessões de usuário

Armazenar informações temporárias de autenticação.

Exemplo:

```text
Sessão do usuário

↓

Redis

↓

Expira após determinado tempo
```

---

## Rate Limiting

Controlar quantidade de requisições.

Exemplo:

```text
Usuário

↓

100 requisições por minuto
```

---

## Filas e processamento assíncrono

Redis pode auxiliar no controle de tarefas.

Exemplo:

```text
Pedido criado

↓

Fila Redis

↓

Processamento posterior
```

---

# Redis em uma aplicação Spring Boot

Um cenário comum:

```text
Cliente

↓

Controller

↓

Service

↓

Redis

↓

Banco PostgreSQL
```

Fluxo:

1. Usuário solicita informação.
2. Aplicação verifica o Redis.
3. Se existir, retorna o dado.
4. Se não existir, consulta o banco.
5. Salva no Redis.
6. Retorna resposta.

---

# Exemplo prático

Sem Redis:

```text
Usuário busca produto

↓

Consulta PostgreSQL

↓

Retorna produto
```

Todas as vezes:

```text
Banco consultado novamente
```

---

Com Redis:

Primeira vez:

```text
Usuário busca produto

↓

PostgreSQL

↓

Salva Redis
```

Próximas vezes:

```text
Usuário busca produto

↓

Redis

↓

Resposta rápida
```

---

# Redis e Docker

Em desenvolvimento, o Redis normalmente é executado através de containers.

Exemplo:

```yaml
services:

  redis:

    image: redis

    ports:
      - "6379:6379"
```

A aplicação Spring Boot conecta:

```text
Spring Boot

↓

Redis Container

↓

Porta 6379
```

---

# Redis não substitui o banco principal

Um erro comum é pensar:

```text
Redis = Banco principal
```

Normalmente não é assim.

Arquitetura comum:

```text
PostgreSQL

↓

Dados permanentes


Redis

↓

Dados temporários/cache
```

---

# Exemplo no projeto analise-dados

Um possível uso:

Sem Redis:

```text
Buscar relatório

↓

Processar dados

↓

Retornar resposta
```

Com Redis:

```text
Primeira consulta

↓

Processa dados

↓

Salva resultado no Redis


Próximas consultas

↓

Redis retorna resultado
```

---

# Boas práticas iniciais

- Utilizar Redis para dados que podem ser recuperados novamente.
- Definir tempo de expiração.
- Não armazenar dados críticos apenas no Redis.
- Monitorar o tamanho do cache.
- Utilizar nomes de chave organizados.

Exemplo:

```text
produto:123

usuario:456

relatorio:2026
```

---

# Erros comuns

- Usar Redis como banco principal sem necessidade.
- Salvar informações sensíveis sem proteção.
- Criar chaves desorganizadas.
- Esquecer que dados podem expirar.
- Não controlar tamanho do cache.

---

# Cola rápida

### Redis

Banco em memória chave-valor.

---

### Principal uso

Cache e dados temporários.

---

### Estrutura:

```text
Chave

↓

Valor
```

---

### Arquitetura comum:

```text
Spring Boot

↓

Redis

↓

PostgreSQL
```

---

# Resumo

Redis é uma tecnologia de armazenamento em memória utilizada principalmente para melhorar desempenho de aplicações.

Ele é muito utilizado para:

- Cache.
- Sessões.
- Tokens.
- Filas.
- Controle de acesso.

Em aplicações Spring Boot modernas, Redis normalmente trabalha junto com o banco principal, acelerando consultas e reduzindo carga no banco de dados.