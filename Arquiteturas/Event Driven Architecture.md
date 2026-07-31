# Event Driven Architecture

**Objetivo:** Entender como funciona a arquitetura orientada a eventos e como ela permite criar sistemas desacoplados utilizando comunicação baseada em eventos.

---

# O que é Event Driven Architecture?

Event Driven Architecture (EDA) é um estilo arquitetural onde os componentes da aplicação se comunicam através de eventos.

A ideia principal:

```text
Algo aconteceu

↓

Um evento é criado

↓

Outros serviços reagem
```

---

# O que é um Evento?

Um evento representa algo que aconteceu no sistema.

Exemplos:

```text
Usuário criado

Pedido realizado

Pagamento aprovado

Produto enviado
```

O evento normalmente representa uma ação já concluída.

Exemplo:

```text
PedidoCriadoEvent
```

Significa:

```text
O pedido já foi criado.
```

---

# Comunicação tradicional

Em uma comunicação síncrona:

```text
Serviço A

↓

Chama Serviço B

↓

Espera resposta
```

Exemplo:

```text
Pedido

↓

Pagamento

↓

Email
```

Problema:

Se o serviço de email estiver indisponível, pode afetar o fluxo.

---

# Comunicação por eventos

Na arquitetura orientada a eventos:

```text
Serviço A

↓

Publica evento

↓

Outros serviços recebem
```

Exemplo:

```text
Pedido criado

↓

Evento PedidoCriado

↓

Email envia mensagem

↓

Estoque atualiza
```

---

# Componentes principais

Uma arquitetura orientada a eventos possui:

```text
Producer

↓

Event

↓

Message Broker

↓

Consumer
```

---

# Producer

É quem cria e publica eventos.

Exemplo:

```text
Serviço de pedidos

↓

PedidoCriadoEvent
```

---

# Consumer

É quem recebe e processa eventos.

Exemplo:

```text
Serviço de estoque

↓

Recebe PedidoCriadoEvent

↓

Atualiza estoque
```

---

# Message Broker

É responsável por transportar mensagens entre serviços.

Exemplos:

```text
Apache Kafka

RabbitMQ

Amazon SQS
```

Ele funciona como intermediário.

---

# Kafka

Kafka é uma plataforma de streaming de eventos.

Características:

- Alta capacidade de processamento.
- Armazenamento de eventos.
- Processamento em tempo real.

Fluxo:

```text
Producer

↓

Topic

↓

Consumer
```

---

# RabbitMQ

RabbitMQ é um message broker baseado em filas.

Fluxo:

```text
Producer

↓

Queue

↓

Consumer
```

Muito utilizado para processamento assíncrono.

---

# Comunicação síncrona x assíncrona

## Síncrona

```text
Serviço A

↓

Chama B

↓

Espera resposta
```

---

## Assíncrona

```text
Serviço A

↓

Publica evento

↓

Continua execução
```

---

# Exemplo em uma aplicação

Sistema de compras:

```text
Usuário compra produto

↓

Pedido criado

↓

Evento PedidoCriado

↓

Serviço de estoque

↓

Serviço de pagamento

↓

Serviço de notificação
```

Cada serviço possui sua responsabilidade.

---

# Vantagens

## Desacoplamento

Os serviços não precisam conhecer diretamente uns aos outros.

Exemplo:

```text
Pedido

↓

Evento

↓

Quem quiser pode consumir
```

---

## Escalabilidade

Consumidores podem ser escalados separadamente.

Exemplo:

```text
Muitos pedidos

↓

Mais consumidores processando
```

---

## Resiliência

Falhas em um serviço não necessariamente interrompem todo o fluxo.

---

# Desvantagens

A arquitetura adiciona complexidade.

Problemas:

- Mais componentes.
- Debug mais difícil.
- Consistência eventual.
- Monitoramento necessário.

---

# Consistência eventual

Como os serviços processam eventos separadamente, os dados podem não atualizar instantaneamente.

Exemplo:

```text
Pedido criado

↓

Evento enviado

↓

Estoque atualizado alguns segundos depois
```

---

# Event Driven no Spring Boot

Exemplo utilizando eventos internos:

```java
public class UserCreatedEvent {

    private Long userId;

}
```

Publicação:

```java
eventPublisher.publishEvent(
    new UserCreatedEvent(id)
);
```

Consumo:

```java
@EventListener
public void handle(
    UserCreatedEvent event
){

}
```

Para sistemas distribuídos, normalmente utilizamos Kafka ou RabbitMQ.

---

# Quando utilizar?

Utilize Event Driven Architecture quando:

- Existem muitos serviços.
- É necessário processamento assíncrono.
- Existem integrações entre sistemas.
- O sistema precisa escalar.

---

# Quando não utilizar?

Para aplicações simples:

```text
CRUD pequeno

↓

Comunicação direta pode ser suficiente
```

---

# Erros comuns

- Criar eventos para tudo.
- Não tratar falhas no consumo.
- Ignorar duplicidade de mensagens.
- Não monitorar filas.
- Confundir evento com comando.

---

# Evento x Comando

Evento:

```text
Algo aconteceu
```

Exemplo:

```text
PedidoCriado
```

---

Comando:

```text
Faça algo
```

Exemplo:

```text
CriarPedido
```

---

# Boas práticas

- Criar eventos claros.
- Evitar eventos gigantes.
- Garantir idempotência nos consumidores.
- Monitorar processamento.
- Definir estratégias para falhas.

---

# Cola rápida

### Event Driven Architecture

Comunicação baseada em eventos.

---

### Fluxo

```text
Producer

↓

Evento

↓

Broker

↓

Consumer
```

---

### Exemplos de Broker

```text
Kafka

RabbitMQ
```

---

# Resumo

Event Driven Architecture permite que sistemas se comuniquem através de eventos, reduzindo acoplamento e permitindo processamento assíncrono.

Fluxo:

```text
Ação acontece

↓

Evento criado

↓

Serviços interessados recebem

↓

Processam informação
```

É uma arquitetura muito utilizada em sistemas distribuídos, microsserviços e aplicações de grande escala.