# RabbitMQ

**Objetivo:** Entender o funcionamento do RabbitMQ, seus principais componentes e como ele é utilizado em aplicações Spring Boot para comunicação assíncrona através de filas e mensagens.

---

# O que é?

RabbitMQ é um Message Broker responsável por receber, armazenar e entregar mensagens entre aplicações.

Ele implementa principalmente o modelo de filas.

Fluxo:

```text
Producer

↓

RabbitMQ

↓

Consumer
```

---

# Por que utilizar RabbitMQ?

RabbitMQ é utilizado quando uma aplicação precisa:

- Processar tarefas em segundo plano.
- Desacoplar serviços.
- Controlar processamento de mensagens.
- Garantir entrega de informações.

Exemplos:

- Envio de e-mails.
- Processamento de arquivos.
- Geração de relatórios.
- Integração entre sistemas.

---

# Arquitetura do RabbitMQ

O fluxo básico:

```text
Producer

↓

Exchange

↓

Queue

↓

Consumer
```

Cada componente possui uma responsabilidade.

---

# Producer

É a aplicação que publica mensagens.

Exemplo:

```text
API Spring Boot

↓

Envia evento
```

Responsável por:

- Criar mensagem.
- Definir destino.
- Publicar no RabbitMQ.

---

# Exchange

O Exchange recebe as mensagens enviadas pelo Producer e decide para qual fila elas serão encaminhadas.

Fluxo:

```text
Producer

↓

Exchange

↓

Queue
```

O Exchange não armazena mensagens.

Ele apenas faz o roteamento.

---

# Queue

A Queue armazena as mensagens até serem consumidas.

Exemplo:

```text
email.queue

↓

Mensagem 1

Mensagem 2

Mensagem 3
```

---

# Consumer

É quem recebe e processa mensagens.

Exemplo:

```text
Serviço de email

↓

Lê fila

↓

Envia mensagem
```

---

# Exchange Types

O RabbitMQ possui diferentes tipos de Exchange.

---

# Direct Exchange

Entrega mensagens utilizando uma chave exata.

Exemplo:

```text
Routing Key:

email
```

Fila:

```text
email.queue
```

Mensagem:

```text
email
```

Resultado:

```text
Fila recebe mensagem
```

---

# Fanout Exchange

Envia a mensagem para todas as filas conectadas.

Exemplo:

```text
                 Exchange

                     ↓

        ┌────────────┼────────────┐

        ↓            ↓            ↓

     Email       Estoque      Log
```

Muito utilizado para eventos.

---

# Topic Exchange

Utiliza padrões na routing key.

Exemplo:

```text
pedido.criado

pedido.cancelado

usuario.criado
```

Permite filtrar mensagens.

---

# Headers Exchange

Utiliza cabeçalhos da mensagem para decidir o destino.

É menos utilizado na maioria das aplicações.

---

# Routing Key

É uma chave utilizada pelo Exchange para decidir o destino da mensagem.

Exemplo:

Mensagem:

```text
pedido.criado
```

Routing Key:

```text
pedido.criado
```

Exchange:

```text
Topic
```

Resultado:

```text
Fila recebe mensagem
```

---

# ACK (Acknowledgment)

RabbitMQ utiliza confirmação de processamento.

Fluxo:

```text
RabbitMQ

↓

Entrega mensagem

↓

Consumer processa

↓

ACK

↓

Remove mensagem
```

---

# Caso ocorra erro

Sem confirmação:

```text
Mensagem

↓

Erro no processamento

↓

Mensagem pode voltar para fila
```

Isso evita perda de dados.

---

# RabbitMQ com Spring Boot

No Spring Boot utilizamos o Spring AMQP.

Dependência:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

---

# Configuração básica

Arquivo:

```properties
spring.rabbitmq.host=localhost

spring.rabbitmq.port=5672

spring.rabbitmq.username=guest

spring.rabbitmq.password=guest
```

---

# Criando uma fila

Exemplo:

```java
@Bean
public Queue filaPedidos(){

    return new Queue(
        "pedido.queue"
    );

}
```

---

# Criando um Producer

Utilizamos:

```java
RabbitTemplate
```

Exemplo:

```java
@Service
@RequiredArgsConstructor
public class PedidoProducer {


    private final RabbitTemplate rabbitTemplate;


    public void enviar(Pedido pedido){

        rabbitTemplate.convertAndSend(
            "pedido.queue",
            pedido
        );

    }

}
```

---

# Criando um Consumer

Utilizamos:

```java
@RabbitListener
```

Exemplo:

```java
@Service
public class PedidoConsumer {


    @RabbitListener(
        queues = "pedido.queue"
    )
    public void receber(Pedido pedido){

        System.out.println(
            pedido
        );

    }

}
```

---

# Exemplo completo

Fluxo:

```text
Cliente

↓

API Spring Boot

↓

RabbitTemplate

↓

RabbitMQ

↓

@RabbitListener

↓

Processamento
```

---

# Exemplo no projeto analise-dados

Processamento de arquivos:

```text
Usuário envia CSV

↓

API recebe arquivo

↓

Publica mensagem

↓

RabbitMQ

↓

Worker processa arquivo

↓

Salva resultado
```

Benefício:

A API não fica esperando o processamento terminar.

---

# RabbitMQ x Comunicação direta

Sem RabbitMQ:

```text
Serviço A

↓

Serviço B

↓

Resposta
```

Problema:

Se Serviço B estiver indisponível:

```text
Falha
```

---

Com RabbitMQ:

```text
Serviço A

↓

RabbitMQ

↓

Serviço B
```

A mensagem pode aguardar.

---

# Boas práticas

- Criar filas com nomes claros.
- Utilizar ACK corretamente.
- Tratar mensagens inválidas.
- Criar DLQ para erros.
- Garantir idempotência.
- Monitorar tamanho das filas.
- Evitar mensagens muito grandes.

---

# Erros comuns

- Não configurar confirmação de mensagens.
- Ignorar falhas no consumidor.
- Criar filas sem estratégia.
- Usar RabbitMQ como banco de dados.
- Não tratar mensagens duplicadas.

---

# Cola rápida

### RabbitMQ

Message Broker baseado em filas.

---

### Fluxo:

```text
Producer

↓

Exchange

↓

Queue

↓

Consumer
```

---

### Principais componentes:

```text
Exchange

Queue

Routing Key

Consumer
```

---

### Spring Boot:

Producer:

```java
RabbitTemplate
```

Consumer:

```java
@RabbitListener
```

---

# Resumo

RabbitMQ é uma ferramenta de mensageria utilizada para comunicação assíncrona entre aplicações.

Ele permite criar sistemas desacoplados, onde produtores enviam mensagens e consumidores processam essas mensagens de forma independente.

No ecossistema Spring Boot, o RabbitMQ é integrado através do Spring AMQP, sendo uma solução muito utilizada para filas, processamento assíncrono e integração entre serviços.