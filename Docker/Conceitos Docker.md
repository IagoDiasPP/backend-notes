# Conceitos Docker

**Objetivo:** Entender o que é Docker, por que ele é utilizado e como ele facilita o desenvolvimento e execução de aplicações.

---

## O que é?

Docker é uma plataforma utilizada para criar, executar e gerenciar containers.

Um container é um ambiente isolado que possui tudo que uma aplicação precisa para funcionar:

- Código.
- Dependências.
- Configurações.
- Bibliotecas.
- Ferramentas necessárias.

Exemplo:

Uma aplicação Spring Boot precisa de:

```text
Java

+

Banco de Dados

+

Configurações
```

O Docker permite empacotar esses ambientes de forma padronizada.

---

## Quando utilizar?

Docker é utilizado quando queremos:

- Evitar problemas de configuração entre máquinas.
- Padronizar ambientes.
- Facilitar instalação de dependências.
- Subir serviços rapidamente.
- Aproximar desenvolvimento e produção.

Exemplo:

Sem Docker:

```text
Desenvolvedor A

Instala Java
Instala MySQL
Configura banco


Desenvolvedor B

Tem versões diferentes

Problemas aparecem
```

Com Docker:

```text
Ambiente Docker

Mesma configuração para todos
```

---

# Conceitos principais

## Imagem (Image)

Uma imagem é um modelo utilizado para criar containers.

Ela contém:

- Sistema base.
- Aplicação.
- Dependências.
- Configurações.

Exemplo:

```text
mysql:8
```

É uma imagem oficial do MySQL versão 8.

---

## Container

Um container é uma instância em execução de uma imagem.

Exemplo:

Imagem:

```text
mysql:8
```

Cria:

```text
Container:

analise-dados-db
```

A imagem é o modelo.

O container é a aplicação rodando.

---

## Docker Engine

É o responsável por executar os containers.

Fluxo:

```text
Comando Docker

        ↓

Docker Engine

        ↓

Container executando
```

---

# Docker x Máquina Virtual

Docker e máquinas virtuais possuem objetivos parecidos, mas funcionam de formas diferentes.

## Máquina Virtual

Possui:

```text
Sistema Operacional completo

        +

Aplicação
```

Consome mais recursos.

---

## Docker

Compartilha o sistema operacional da máquina.

Possui:

```text
Aplicação

        +

Dependências
```

É mais leve e rápido.

---

# Exemplo prático

Sem Docker:

Para usar MySQL:

```text
Baixar MySQL

Instalar

Configurar usuário

Configurar porta

Criar banco
```

Com Docker:

```bash
docker run mysql:8
```

O ambiente é criado automaticamente.

---

# Docker em projetos Spring Boot

Um projeto normalmente possui:

```text
Spring Boot API

        +

Banco de Dados

        +

Docker
```

Exemplo:

```text
Container 1

Spring Boot


Container 2

MySQL
```

Eles podem se comunicar através de uma rede Docker.

---

# Docker Hub

O Docker Hub é um repositório de imagens Docker.

Exemplos de imagens:

```text
mysql

postgres

redis

nginx

openjdk
```

As imagens podem ser baixadas através do comando:

```bash
docker pull nome-da-imagem
```

Exemplo:

```bash
docker pull mysql:8
```

---

# Erros comuns

- Confundir imagem com container.
- Achar que Docker substitui código da aplicação.
- Não entender persistência de dados.
- Apagar containers sem saber o impacto.
- Não entender portas.

---

# Boas práticas

- Utilizar imagens oficiais quando possível.
- Definir versões das imagens.
- Não utilizar `latest` em projetos importantes.
- Documentar como executar o ambiente.
- Utilizar Docker Compose para múltiplos serviços.

---

# Resumo

Docker permite criar ambientes isolados e padronizados para executar aplicações.

Os conceitos principais são:

```text
Imagem

↓

Container

↓

Aplicação executando
```

Em projetos backend modernos, Docker facilita o desenvolvimento, testes e implantação das aplicações.