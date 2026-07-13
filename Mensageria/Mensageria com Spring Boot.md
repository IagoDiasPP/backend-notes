# Mensageria com Spring Boot

**Objetivo:** Entender como integrar sistemas de mensageria em aplicações Spring Boot, utilizando ferramentas como RabbitMQ e Kafka para criar comunicação assíncrona entre serviços.

---

# O que é?

O Spring Boot possui integrações oficiais que facilitam o uso de sistemas de mensageria.

Ele permite que aplicações enviem e recebam mensagens utilizando abstrações prontas.

Arquitetura:

```text
Spring Boot

↓

Message Broker

↓

Outro Serviço
```

---

# Por que utilizar mensageria no Spring Boot?

Mensageria é utilizada para:

- Processamentos demorados.
- Comunicação entre microsserviços.
- Desacoplamento de aplicações.
- Processamento em segundo plano.
- Integração entre sistemas.

Exemplo:

```text
API recebe pedido

↓

Envia mensagem

↓

Processamento continua em outro serviço
```

---

# Mensageria x Comunicação REST

Uma API REST normalmente funciona de forma síncrona.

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

A aplicação espera todas as respostas.

---

Com mensageria:

```text
Cliente

↓

API Pedido

↓

Mensagem

↓

Broker

↓

Processamento posterior
```

A aplicação não precisa esperar.

---

# RabbitMQ no Spring Boot

Para RabbitMQ utilizamos:

```text
Spring AMQP
```

Ele fornece integração com o protocolo AMQP.

---

# Dependência RabbitMQ

Adicionar no:

```xml
pom.xml
```

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

---

# Configuração RabbitMQ

Exemplo:

```properties
spring.rabbitmq.host=localhost

spring.rabbitmq.port=5672

spring.rabbitmq.username=guest

spring.rabbitmq.password=guest
```

---

# Criando uma fila

Utilizamos um Bean:

```java
@Configuration
public class RabbitConfig {


    @Bean
    public Queue pedidoQueue(){

        return new Queue(
            "pedido.queue"
        );

    }

}
```

---

# Enviando mensagens com RabbitMQ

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

# Recebendo mensagens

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

# Fluxo RabbitMQ

```text
Service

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

# Kafka no Spring Boot

Para Kafka utilizamos:

```text
Spring Kafka
```

Ele fornece integração com produtores e consumidores Kafka.

---

# Dependência Kafka

Adicionar no:

```xml
pom.xml
```

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

---

# Configuração Kafka

Exemplo:

```properties
spring.kafka.bootstrap-servers=localhost:9092
```

---

# Enviando mensagens com Kafka

Utilizamos:

```java
KafkaTemplate
```

Exemplo:

```java
@Service
@RequiredArgsConstructor
public class EventoProducer {


    private final KafkaTemplate<String, Object> kafkaTemplate;


    public void enviar(Object evento){

        kafkaTemplate.send(
            "pedido-topic",
            evento
        );

    }

}
```

---

# Consumindo mensagens Kafka

Utilizamos:

```java
@KafkaListener
```

Exemplo:

```java
@Service
public class EventoConsumer {


    @KafkaListener(
        topics = "pedido-topic",
        groupId = "processamento"
    )
    public void consumir(Object evento){

        System.out.println(
            evento
        );

    }

}
```

---

# Fluxo Kafka

```text
Service

↓

KafkaTemplate

↓

Kafka Topic

↓

@KafkaListener

↓

Processamento
```

---

# Organização no projeto

Uma boa organização:

```text
src/main/java

├── controller

├── service

├── repository

├── messaging

│
├── producer

│
└── consumer
```

---

# Exemplo de estrutura

```text
messaging

├── PedidoProducer.java

├── PedidoConsumer.java

└── MensageriaConfig.java
```

Separar mensageria evita misturar lógica de negócio com comunicação.

---

# Exemplo no projeto analise-dados

Processamento de arquivos:

Fluxo:

```text
Usuário envia arquivo

↓

Controller recebe

↓

Service salva dados

↓

Producer envia evento

↓

Fila Kafka/RabbitMQ

↓

Consumer processa análise

↓

Resultado salvo
```

---

# Tratamento de erros

Mensagens podem falhar.

Exemplo:

```text
Mensagem recebida

↓

Erro no processamento

↓

Retry

↓

Falha novamente

↓

Dead Letter Queue
```

---

# Retry

Permite tentar processar novamente.

Exemplo:

```text
Tentativa 1

↓

Erro


Tentativa 2

↓

Erro


Tentativa 3

↓

Sucesso
```

---

# Idempotência

Consumidores devem suportar mensagens duplicadas.

Exemplo:

Mensagem:

```json
{
 "id":100
}
```

Processamento:

```text
Primeira vez:

Pedido criado


Segunda vez:

Ignorar
```

---

# Boas práticas

- Separar producers e consumers.
- Criar contratos de mensagens.
- Não enviar entidades diretamente.
- Utilizar DTOs para mensagens.
- Tratar falhas.
- Utilizar logs.
- Monitorar filas e tópicos.
- Garantir idempotência.

---

# Erros comuns

- Colocar lógica de negócio dentro do Consumer.
- Criar mensagens muito grandes.
- Não tratar erros.
- Ignorar mensagens duplicadas.
- Misturar RabbitMQ e Kafka sem necessidade.
- Não versionar contratos.

---

# Cola rápida

## RabbitMQ

Dependência:

```xml
spring-boot-starter-amqp
```

Producer:

```java
RabbitTemplate
```

Consumer:

```java
@RabbitListener
```

---

## Kafka

Dependência:

```xml
spring-kafka
```

Producer:

```java
KafkaTemplate
```

Consumer:

```java
@KafkaListener
```

---

Fluxo:

```text
Spring Boot

↓

Broker

↓

Consumer
```

---

# Resumo

O Spring Boot facilita a integração com sistemas de mensageria através de bibliotecas oficiais.

RabbitMQ é muito utilizado para filas e processamento assíncrono, enquanto Kafka é utilizado para eventos e grandes volumes de dados.

Utilizando essas ferramentas, aplicações Spring Boot conseguem ser mais desacopladas, escaláveis e preparadas para arquiteturas distribuídas.