# Filas e Eventos

**Objetivo:** Entender como funcionam filas e eventos em sistemas de mensageria, suas diferenças, quando utilizar cada abordagem e como elas são aplicadas em arquiteturas backend.

---

# O que é uma fila?

Uma fila (Queue) é uma estrutura onde mensagens são armazenadas até que um consumidor possa processá-las.

O funcionamento segue o conceito:

```text
First In

↓

First Out
```

Ou seja:

```text
Primeira mensagem enviada

↓

Primeira mensagem processada
```

---

# Funcionamento de uma fila

Fluxo básico:

```text
Producer

↓

Queue

↓

Consumer
```

Exemplo:

```text
Aplicação de pedidos

↓

Fila de pagamentos

↓

Serviço de pagamento
```

---

# Exemplo prático

Imagine uma loja virtual.

Quando um usuário finaliza uma compra:

```text
Pedido criado

↓

Mensagem enviada

↓

Fila de pagamento

↓

Serviço processa pagamento
```

A aplicação principal não precisa esperar o pagamento terminar.

---

# Componentes de uma fila

Uma fila possui:

## Producer

Responsável por enviar mensagens.

Exemplo:

```text
Serviço de pedidos

↓

Mensagem
```

---

## Queue

Local onde a mensagem fica armazenada.

Exemplo:

```text
payment.queue

↓

Mensagem 001
Mensagem 002
Mensagem 003
```

---

## Consumer

Responsável por consumir mensagens.

Exemplo:

```text
Serviço de pagamento

↓

Processa mensagem
```

---

# Múltiplos consumidores

Uma fila pode possuir vários consumidores.

Exemplo:

```text
             Queue

               ↓

     ┌─────────┼─────────┐

     ↓         ↓         ↓

Consumer 1 Consumer 2 Consumer 3
```

As mensagens são distribuídas entre eles.

Isso permite:

- Maior processamento.
- Escalabilidade.
- Balanceamento de carga.

---

# O que acontece quando um consumidor falha?

Uma das vantagens da fila é armazenar mensagens até o processamento.

Exemplo:

```text
Mensagem

↓

Fila

↓

Consumer indisponível
```

A mensagem continua armazenada.

Quando o consumidor voltar:

```text
Consumer online

↓

Processa mensagens pendentes
```

---

# Confirmação de processamento (ACK)

Normalmente, o consumidor precisa confirmar que processou a mensagem.

Essa confirmação é chamada de:

```text
ACK (Acknowledgment)
```

Fluxo:

```text
Broker

↓

Entrega mensagem

↓

Consumer processa

↓

Envia ACK

↓

Mensagem removida
```

---

# Caso ocorra erro

Se o processamento falhar:

```text
Broker

↓

Entrega mensagem

↓

Consumer falha

↓

Sem ACK
```

A mensagem pode:

- Voltar para a fila.
- Ser reenviada.
- Ir para uma fila de erro.

---

# Dead Letter Queue (DLQ)

Uma Dead Letter Queue é uma fila utilizada para mensagens que não puderam ser processadas.

Fluxo:

```text
Mensagem

↓

Fila principal

↓

Erro várias vezes

↓

Dead Letter Queue
```

Utilizada para:

- Analisar erros.
- Corrigir mensagens.
- Evitar bloqueio da fila principal.

---

# O que é um evento?

Um evento representa algo que aconteceu no sistema.

Exemplos:

```text
UsuarioCriado

PedidoRealizado

PagamentoAprovado

ProdutoAtualizado
```

Um evento descreve uma mudança de estado.

---

# Eventos x Comandos

É importante diferenciar.

---

# Comando

Representa uma ação que alguém deseja executar.

Exemplo:

```text
CriarPedido
```

Significa:

"Faça essa ação."

---

# Evento

Representa algo que já aconteceu.

Exemplo:

```text
PedidoCriado
```

Significa:

"Essa ação aconteceu."

---

Comparação:

| Comando | Evento |
|---|---|
| Solicita ação | Informa algo ocorrido |
| Possui intenção | Representa fato |
| Ex: CriarUsuário | Ex: UsuárioCriado |

---

# Arquitetura orientada a eventos

Em uma arquitetura orientada a eventos, serviços reagem a acontecimentos.

Exemplo:

```text
PedidoCriado

↓

       Broker

↓

┌──────────────┐

Pagamento

Estoque

Notificação
```

Cada serviço decide se precisa consumir aquele evento.

---

# Filas x Eventos

Apesar de relacionados, possuem objetivos diferentes.

---

# Filas

Normalmente usadas para tarefas.

Exemplo:

```text
Enviar email

Processar arquivo

Gerar relatório
```

Uma mensagem geralmente é consumida por um único consumidor.

---

# Eventos

Usados para comunicar acontecimentos.

Exemplo:

```text
Pedido criado
```

Vários serviços podem reagir.

---

# Exemplo comparativo

## Fila

```text
Gerar relatório

↓

Fila

↓

Worker gera relatório
```

A tarefa será executada uma vez.

---

## Evento

```text
PedidoCriado

↓

Broker

↓

Pagamento

↓

Estoque

↓

Email
```

Vários serviços podem receber.

---

# Mensageria no projeto analise-dados

Um exemplo utilizando fila:

```text
Usuário envia arquivo CSV

↓

API recebe arquivo

↓

Mensagem enviada para fila

↓

Worker processa dados

↓

Resultado salvo
```

Benefício:

A API responde rapidamente:

```text
Arquivo recebido com sucesso.

Processamento iniciado.
```

---

# Exemplo utilizando evento:

```text
AnaliseConcluida

↓

Broker

↓

EnviarEmail

↓

AtualizarDashboard

↓

RegistrarLog
```

Cada serviço reage independentemente.

---

# Boas práticas

- Criar mensagens pequenas e claras.
- Definir contratos de mensagens.
- Utilizar identificadores únicos.
- Garantir idempotência.
- Tratar mensagens duplicadas.
- Utilizar DLQ para erros.
- Monitorar filas.

---

# Idempotência

Um consumidor deve conseguir processar a mesma mensagem mais de uma vez sem causar problemas.

Exemplo:

Mensagem:

```json
{
 "pedidoId": 100
}
```

Se for recebida duas vezes:

```text
Primeira execução

↓

Pedido processado


Segunda execução

↓

Ignorar duplicação
```

---

# Erros comuns

- Confundir evento com comando.
- Criar mensagens gigantes.
- Não tratar falhas.
- Não utilizar ACK.
- Ignorar mensagens duplicadas.
- Não possuir fila de erros.

---

# Cola rápida

### Queue

Fila de mensagens.

---

### Event

Algo que aconteceu.

---

### Producer

Envia mensagens.

---

### Consumer

Processa mensagens.

---

### ACK

Confirma processamento.

---

### DLQ

Fila de mensagens com erro.

---

Fluxo:

```text
Producer

↓

Queue / Topic

↓

Consumer
```

---

# Resumo

Filas e eventos são conceitos fundamentais em sistemas distribuídos.

Filas são utilizadas principalmente para processamento de tarefas assíncronas, enquanto eventos são utilizados para comunicar mudanças que aconteceram no sistema.

Em aplicações Spring Boot, esses conceitos são aplicados através de ferramentas como RabbitMQ e Kafka para criar sistemas desacoplados e escaláveis.