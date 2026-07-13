# Kafka

**Objetivo:** Entender o Apache Kafka, seus conceitos principais, diferenças em relação ao RabbitMQ e como ele é utilizado em sistemas distribuídos e aplicações Spring Boot.

---

# O que é?

Apache Kafka é uma plataforma distribuída de eventos (event streaming platform).

Ele permite que aplicações publiquem, armazenem e consumam grandes volumes de eventos em tempo real.

Fluxo:

```text
Producer

↓

Kafka

↓

Consumer
```

---

# Por que utilizar Kafka?

Kafka é utilizado quando sistemas precisam trabalhar com:

- Grande volume de mensagens.
- Processamento em tempo real.
- Histórico de eventos.
- Comunicação entre muitos serviços.
- Integração de sistemas distribuídos.

Exemplos:

- Processamento de dados em tempo real.
- Logs de aplicações.
- Rastreamento de usuários.
- Sistemas financeiros.
- Monitoramento.

---

# Kafka x RabbitMQ

Ambos trabalham com mensagens, mas possuem objetivos diferentes.

---

# RabbitMQ

Foco:

```text
Fila de tarefas
```

Exemplo:

```text
Enviar email

↓

Fila

↓

Consumidor processa
```

Características:

- Mensagem geralmente é removida após consumo.
- Excelente para tarefas assíncronas.
- Roteamento através de Exchanges.

---

# Kafka

Foco:

```text
Fluxo de eventos
```

Exemplo:

```text
PedidoCriado

↓

Kafka

↓

Vários serviços consomem
```

Características:

- Eventos ficam armazenados.
- Alto volume de dados.
- Consumidores controlam sua leitura.

---

# Arquitetura do Kafka

Principais componentes:

```text
Producer

↓

Topic

↓

Partition

↓

Consumer
```

---

# Producer

É quem envia eventos para o Kafka.

Exemplo:

```text
Sistema de pedidos

↓

Evento PedidoCriado
```

---

# Topic

Um Topic é um canal onde os eventos são armazenados.

Exemplo:

```text
pedido-events
```

Dentro dele:

```text
PedidoCriado

PedidoPago

PedidoCancelado
```

---

# Partition

Um Topic pode ser dividido em Partitions.

Exemplo:

```text
Topic: pedidos


Partition 1

Partition 2

Partition 3
```

As partitions permitem:

- Paralelismo.
- Maior desempenho.
- Escalabilidade.

---

# Offset

Cada mensagem dentro de uma partition possui uma posição chamada offset.

Exemplo:

```text
Partition


Offset 0

Mensagem A


Offset 1

Mensagem B


Offset 2

Mensagem C
```

O consumidor usa o offset para saber onde parou.

---

# Consumer

É quem lê eventos do Kafka.

Exemplo:

```text
Serviço de pagamento

↓

Consome PedidoCriado
```

---

# Consumer Group

Consumidores podem ser organizados em grupos.

Exemplo:

```text
Topic

↓

Consumer Group Pagamento

Consumer Group Estoque
```

Cada grupo recebe os eventos de forma independente.

---

# Exemplo prático

Evento:

```json
{
    "pedidoId":100,
    "valor":250
}
```

Publicado:

```text
Pedido Service

↓

Kafka Topic
```

Consumidores:

```text
Pagamento Service

↓

Processa pagamento


Estoque Service

↓

Atualiza estoque
```

---

# Retenção de mensagens

Uma diferença importante:

No Kafka, mensagens não são removidas automaticamente após consumo.

Elas permanecem por um período definido.

Exemplo:

```text
Evento criado

↓

Kafka armazena

↓

30 dias

↓

Remove
```

---

# Kafka e processamento em tempo real

Kafka é muito utilizado para análise de dados.

Exemplo:

```text
Usuário realiza ação

↓

Evento enviado

↓

Kafka

↓

Sistema analisa em tempo real
```

---

# Kafka com Spring Boot

No Spring Boot utilizamos:

```text
Spring Kafka
```

Dependência:

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

---

# Configuração básica

Exemplo:

```properties
spring.kafka.bootstrap-servers=localhost:9092
```

Indica onde o Kafka está executando.

---

# Criando um Producer

Utilizamos:

```java
KafkaTemplate
```

Exemplo:

```java
@Service
@RequiredArgsConstructor
public class PedidoProducer {


    private final KafkaTemplate<String, Pedido> kafkaTemplate;


    public void enviar(Pedido pedido){

        kafkaTemplate.send(
            "pedido-topic",
            pedido
        );

    }

}
```

---

# Criando um Consumer

Utilizamos:

```java
@KafkaListener
```

Exemplo:

```java
@Service
public class PedidoConsumer {


    @KafkaListener(
        topics = "pedido-topic",
        groupId = "pagamento"
    )
    public void receber(Pedido pedido){

        System.out.println(
            pedido
        );

    }

}
```

---

# Fluxo completo no Spring Boot

```text
Controller

↓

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

# Exemplo no projeto analise-dados

Um possível uso:

Análise de eventos:

```text
Usuário envia dados

↓

API publica evento

↓

Kafka

↓

Serviço de análise consome

↓

Processa informações
```

Outro exemplo:

```text
Eventos de vendas

↓

Kafka

↓

Dashboard atualizado em tempo real
```

---

# RabbitMQ x Kafka

| RabbitMQ | Kafka |
|---|---|
| Focado em filas | Focado em eventos |
| Mensagem consumida geralmente uma vez | Eventos podem ser lidos novamente |
| Menor volume | Altíssimo volume |
| Tarefas assíncronas | Streaming de eventos |
| Exchange e Queue | Topic e Partition |

---

# Quando utilizar Kafka?

Utilize Kafka para:

- Grandes volumes de eventos.
- Sistemas distribuídos.
- Processamento em tempo real.
- Data pipelines.
- Auditoria de eventos.

---

# Quando não utilizar Kafka?

Evite quando:

- A aplicação é simples.
- Existe apenas uma fila de tarefas.
- O volume é baixo.
- RabbitMQ resolve o problema.

---

# Boas práticas

- Criar nomes claros para Topics.
- Controlar tamanho das mensagens.
- Definir estratégia de retenção.
- Monitorar consumidores.
- Controlar erros de processamento.
- Garantir idempotência.

---

# Erros comuns

- Usar Kafka como banco de dados.
- Criar muitos Topics sem organização.
- Ignorar gerenciamento de offsets.
- Não tratar mensagens duplicadas.
- Enviar objetos gigantes.

---

# Cola rápida

### Kafka

Plataforma de eventos distribuída.

---

### Principais conceitos:

```text
Topic

Partition

Offset

Consumer Group
```

---

### Spring Boot:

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
Producer

↓

Topic

↓

Consumer
```

---

# Resumo

Kafka é uma plataforma de mensageria focada em eventos e processamento de grandes volumes de dados.

Diferente de filas tradicionais, ele mantém os eventos armazenados por um período e permite que diferentes consumidores leiam esses eventos conforme sua necessidade.

No ecossistema Spring Boot, o Kafka é utilizado através do Spring Kafka para criar aplicações distribuídas, escaláveis e orientadas a eventos.