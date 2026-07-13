# Introdução à Mensageria

**Objetivo:** Entender o conceito de mensageria, comunicação assíncrona e como sistemas utilizam mensagens para trocar informações de forma desacoplada.

---

# O que é?

Mensageria é um modelo de comunicação onde aplicações trocam informações através de mensagens.

Ao invés de um sistema chamar diretamente outro sistema, ele envia uma mensagem para um intermediário chamado **Message Broker**.

Fluxo:

```text
Serviço A

↓

Mensagem

↓

Message Broker

↓

Serviço B
```

---

# Por que utilizar mensageria?

Em sistemas grandes, uma aplicação pode depender de vários outros serviços.

Exemplo:

```text
Pedido realizado

↓

Pagamento

↓

Estoque

↓

Notificação

↓

E-mail
```

Se tudo for feito de forma síncrona:

```text
Serviço A

↓

Espera Serviço B

↓

Espera Serviço C

↓

Espera Serviço D
```

A aplicação fica mais lenta e mais acoplada.

---

# Comunicação síncrona x assíncrona

## Comunicação síncrona

Um serviço chama outro e espera a resposta.

Exemplo:

```text
Cliente

↓

API Pedido

↓

API Pagamento

↓

Resposta
```

Características:

- Resposta imediata.
- Maior acoplamento.
- Um serviço depende do outro estar disponível.

---

## Comunicação assíncrona

O serviço envia uma mensagem e continua sua execução.

Exemplo:

```text
API Pedido

↓

Mensagem

↓

Broker

↓

Processamento posterior
```

Características:

- Menor acoplamento.
- Melhor escalabilidade.
- Processamento em segundo plano.

---

# O que é uma mensagem?

Uma mensagem é uma informação enviada entre sistemas.

Exemplo:

```json
{
    "pedidoId": 100,
    "usuarioId": 20,
    "valor": 150.00
}
```

Ela representa um evento ou uma tarefa que precisa ser processada.

---

# Componentes da mensageria

Uma arquitetura de mensageria possui alguns elementos principais.

---

# Producer

É quem envia a mensagem.

Exemplo:

```text
Aplicação de pedidos

↓

Envia evento
```

Responsável por:

- Criar mensagens.
- Publicar eventos.
- Enviar dados ao broker.

---

# Consumer

É quem recebe e processa a mensagem.

Exemplo:

```text
Serviço de estoque

↓

Recebe evento
```

Responsável por:

- Consumir mensagens.
- Executar regras.
- Confirmar processamento.

---

# Message Broker

É o intermediário responsável por receber, armazenar e entregar mensagens.

Exemplos:

- RabbitMQ.
- Apache Kafka.
- ActiveMQ.

Fluxo:

```text
Producer

↓

Broker

↓

Consumer
```

---

# Queue (Fila)

Uma fila armazena mensagens até que um consumidor processe.

Exemplo:

```text
Fila de pagamentos

Mensagem 1

Mensagem 2

Mensagem 3
```

O consumidor pega uma mensagem por vez.

---

# Topic (Tópico)

Um tópico representa um canal de eventos.

Diferente de uma fila, vários consumidores podem receber o mesmo evento.

Exemplo:

Evento:

```text
PedidoCriado
```

Consumidores:

```text
Estoque

↓

Recebe evento


Pagamento

↓

Recebe evento


Notificação

↓

Recebe evento
```

---

# Arquitetura orientada a eventos

Mensageria é muito utilizada em arquiteturas baseadas em eventos.

Um evento representa algo que aconteceu.

Exemplo:

```text
PedidoCriado

PagamentoAprovado

UsuarioCadastrado
```

Fluxo:

```text
Acontecimento

↓

Evento publicado

↓

Serviços interessados processam
```

---

# Exemplo prático

Sistema de loja:

Sem mensageria:

```text
Cliente cria pedido

↓

Sistema salva pedido

↓

Chama pagamento

↓

Chama estoque

↓

Envia email

↓

Retorna resposta
```

Problemas:

- Muitas dependências.
- Maior tempo de resposta.
- Falha em um serviço afeta todos.

---

Com mensageria:

```text
Cliente cria pedido

↓

Pedido salvo

↓

Evento PedidoCriado

↓

Broker

↓

Serviços processam
```

Agora:

```text
Pagamento

↓

Estoque

↓

Email
```

Podem trabalhar independentemente.

---

# Vantagens da mensageria

## Desacoplamento

Serviços não precisam conhecer detalhes uns dos outros.

Exemplo:

```text
Pedido

↓

Evento

↓

Quem quiser consumir pode receber
```

---

## Escalabilidade

Podemos aumentar consumidores.

Exemplo:

```text
1 consumidor

↓

10 consumidores
```

Mais mensagens podem ser processadas.

---

## Resiliência

Se um serviço estiver indisponível:

```text
Mensagem

↓

Fica armazenada no broker

↓

Processada depois
```

---

# Desvantagens da mensageria

Mensageria também adiciona complexidade.

Desafios:

- Monitoramento.
- Garantia de entrega.
- Mensagens duplicadas.
- Ordenação.
- Tratamento de falhas.

---

# Garantia de entrega

Sistemas de mensageria precisam definir como uma mensagem será entregue.

Exemplos:

## At most once

Pode perder mensagens.

```text
Envia uma vez

↓

Não tenta novamente
```

---

## At least once

Garante entrega, mas pode duplicar.

```text
Envia

↓

Confirmação

↓

Pode repetir
```

---

## Exactly once

Tenta garantir processamento único.

É mais complexo.

---

# Mensageria em aplicações Spring Boot

No ecossistema Java, é comum utilizar:

RabbitMQ:

```text
Spring Boot

↓

Spring AMQP

↓

RabbitMQ
```

Kafka:

```text
Spring Boot

↓

Spring Kafka

↓

Kafka
```

---

# Exemplo no projeto analise-dados

Um possível uso:

Processamento de arquivos:

```text
Usuário envia arquivo

↓

API recebe

↓

Publica mensagem

↓

Fila de processamento

↓

Worker analisa dados

↓

Resultado salvo
```

A API não precisa esperar o processamento terminar.

---

# Boas práticas iniciais

- Definir claramente os eventos.
- Criar mensagens simples.
- Evitar colocar regras de negócio dentro da mensagem.
- Tratar falhas.
- Garantir idempotência.
- Monitorar filas e consumidores.

---

# Erros comuns

- Usar mensageria sem necessidade.
- Criar mensagens muito grandes.
- Não tratar mensagens duplicadas.
- Não monitorar consumidores.
- Misturar comunicação síncrona e assíncrona sem planejamento.

---

# Cola rápida

### Producer

Quem envia mensagens.

---

### Consumer

Quem recebe mensagens.

---

### Broker

Intermediário das mensagens.

---

### Queue

Fila de mensagens.

---

### Topic

Canal de eventos.

---

Fluxo:

```text
Producer

↓

Broker

↓

Consumer
```

---

# Resumo

Mensageria permite que sistemas se comuniquem através de mensagens, reduzindo acoplamento e aumentando escalabilidade.

Os principais conceitos são:

- Producer.
- Consumer.
- Message Broker.
- Queue.
- Topic.
- Eventos.

Em aplicações Spring Boot modernas, ferramentas como RabbitMQ e Kafka são utilizadas para criar sistemas mais distribuídos, resilientes e escaláveis.