# ECS

**Objetivo:** Entender o que é o Amazon ECS e como ele permite executar aplicações utilizando containers na AWS.

---

# O que é ECS?

ECS (Elastic Container Service) é o serviço da AWS para executar e gerenciar containers.

Ele permite rodar aplicações containerizadas sem precisar administrar manualmente os servidores.

Exemplo:

```text
Aplicação Docker

↓

ECS

↓

AWS
```

---

# Containers

Container é uma forma de empacotar uma aplicação junto com suas dependências.

Exemplo:

```text
Aplicação Spring Boot

+

Java

+

Configurações

↓

Container Docker
```

---

# Principais conceitos do ECS

## Cluster

Grupo onde os containers são executados.

Exemplo:

```text
Cluster

├── Serviço API

└── Serviço Worker
```

---

## Task Definition

Define como o container deve ser executado.

Contém:

```text
Imagem Docker

CPU

Memória

Portas

Variáveis de ambiente
```

---

## Service

Mantém uma quantidade desejada de containers rodando.

Exemplo:

```text
Desejado: 3 instâncias

↓

ECS mantém 3 containers ativos
```

---

# Fluxo de uma aplicação Spring Boot no ECS

```text
Código

↓

Docker Image

↓

Container Registry

↓

ECS

↓

Aplicação rodando
```

---

# ECS x EC2

## EC2

Você gerencia:

```text
Servidor

Sistema operacional

Configuração
```

---

## ECS

A AWS ajuda a gerenciar:

```text
Containers

Execução

Escalabilidade
```

---

# ECS e Docker

O ECS utiliza imagens Docker.

Fluxo:

```text
Dockerfile

↓

Imagem Docker

↓

ECS executa container
```

---

# ECS e Load Balancer

Um cenário comum:

```text
Usuário

↓

Load Balancer

↓

ECS

↓

Containers
```

O Load Balancer distribui requisições entre containers.

---

# Escalabilidade

O ECS permite aumentar ou diminuir containers.

Exemplo:

```text
Pouco acesso

↓

2 containers


Muito acesso

↓

10 containers
```

---

# Quando utilizar?

Utilize ECS quando:

- A aplicação utiliza Docker.
- Precisa executar containers na nuvem.
- Precisa escalar serviços.
- Quer reduzir gerenciamento de infraestrutura.

---

# Erros comuns

- Criar containers sem controle de recursos.
- Não configurar variáveis corretamente.
- Ignorar monitoramento.
- Não definir estratégia de escala.

---

# Boas práticas

- Criar imagens Docker pequenas.
- Usar variáveis de ambiente.
- Monitorar containers.
- Definir limites de CPU e memória.
- Utilizar IAM corretamente.

---

# Cola rápida

### ECS

Serviço AWS para executar containers.

---

### Componentes

```text
Cluster

↓

Task Definition

↓

Service

↓

Container
```

---

# Resumo

ECS permite executar aplicações Docker na AWS de forma gerenciada.

Fluxo:

```text
Aplicação

↓

Docker

↓

ECS

↓

Containers em execução
```

É uma solução muito utilizada para hospedar APIs e microsserviços.
```