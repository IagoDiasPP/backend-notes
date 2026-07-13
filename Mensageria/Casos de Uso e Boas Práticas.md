# Casos de Uso e Boas Práticas

**Objetivo:** Entender onde utilizar mensageria em aplicações reais, identificar quando RabbitMQ ou Kafka são adequados e aplicar boas práticas para criar sistemas confiáveis e escaláveis.

---

# Quando utilizar mensageria?

Mensageria é indicada quando uma aplicação precisa executar tarefas de forma assíncrona ou comunicar serviços sem criar dependências diretas.

Exemplos:

- Processamentos demorados.
- Comunicação entre microsserviços.
- Envio de notificações.
- Integração entre sistemas.
- Processamento de eventos.

---

# Processamento assíncrono

Um dos principais usos da mensageria é executar tarefas que não precisam bloquear uma requisição.

Exemplo:

Sem mensageria:

```text
Usuário envia arquivo

↓

API processa arquivo

↓

Aguarda processamento

↓

Retorna resposta
```

Problema:

- Tempo de resposta alto.
- Pode ocorrer timeout.
- Consome recursos da API.

---

Com mensageria:

```text
Usuário envia arquivo

↓

API recebe

↓

Envia mensagem

↓

Retorna resposta

↓

Worker processa arquivo
```

Benefício:

A aplicação responde rapidamente.

---

# Envio de e-mails

Um caso comum é separar o envio de e-mails do fluxo principal.

Exemplo:

```text
Usuário cria conta

↓

Evento UsuarioCriado

↓

Fila

↓

Serviço de Email
```

Vantagens:

- Cadastro não depende do servidor de e-mail.
- Falhas podem ser tratadas depois.
- Melhor experiência para o usuário.

---

# Processamento de pagamentos

Sistemas financeiros frequentemente utilizam eventos.

Exemplo:

```text
Pedido criado

↓

Evento PedidoCriado

↓

Pagamento processa

↓

Evento PagamentoAprovado

↓

Estoque atualizado
```

Cada serviço trabalha de forma independente.

---

# Atualização de estoque

Exemplo:

```text
Compra realizada

↓

Evento CompraRealizada

↓

Serviço de estoque consome

↓

Remove quantidade disponível
```

---

# Geração de relatórios

Relatórios pesados podem ser processados em segundo plano.

Fluxo:

```text
Usuário solicita relatório

↓

Mensagem enviada

↓

Worker gera relatório

↓

Arquivo disponível
```

---

# Integração entre sistemas

Empresas possuem vários sistemas diferentes.

Exemplo:

```text
Sistema de vendas

↓

Evento

↓

ERP

↓

Sistema financeiro
```

A mensageria facilita essa comunicação.

---

# Auditoria e histórico de eventos

Kafka é muito utilizado para armazenar eventos.

Exemplo:

```text
UsuarioCriado

PedidoCriado

PagamentoRealizado
```

Esses eventos podem ser utilizados para:

- Auditoria.
- Relatórios.
- Análises.
- Rastreamento.

---

# RabbitMQ x Kafka: quando escolher?

## Utilize RabbitMQ quando:

- Precisa de filas de tarefas.
- Quer processamento assíncrono simples.
- Precisa de confirmação de mensagens.
- O volume não é extremamente alto.

Exemplos:

```text
Enviar email

Processar arquivo

Gerar relatório
```

---

## Utilize Kafka quando:

- Possui grande volume de eventos.
- Precisa de processamento em tempo real.
- Muitos sistemas precisam consumir os mesmos eventos.
- Precisa manter histórico.

Exemplos:

```text
Logs

Eventos de usuários

Dados de sensores
```

---

# Mensageria no projeto analise-dados

Um exemplo real:

Usuário envia um arquivo para análise.

Fluxo:

```text
Cliente

↓

API Spring Boot

↓

Salva arquivo

↓

Publica evento AnaliseSolicitada

↓

Broker

↓

Serviço de processamento

↓

Resultado salvo
```

---

Benefícios:

- API não fica bloqueada.
- Processamento pode escalar.
- Falhas podem ser recuperadas.
- Serviços ficam separados.

---

# Boas práticas

---

# 1. Criar mensagens bem definidas

Uma mensagem deve conter apenas informações necessárias.

Exemplo:

```json
{
    "id":100,
    "tipo":"PEDIDO_CRIADO",
    "data":"2026-01-01"
}
```

Evite:

```json
{
    "objetoCompletoGigante":"..."
}
```

---

# 2. Utilizar DTOs para mensagens

Evite enviar entidades do banco.

Ruim:

```java
PedidoEntity
```

Melhor:

```java
PedidoCriadoEvent
```

Motivos:

- Menor acoplamento.
- Contrato mais claro.
- Maior segurança.

---

# 3. Garantir idempotência

Mensagens podem ser entregues mais de uma vez.

O consumidor deve suportar isso.

Exemplo:

```text
Mensagem:

Pagamento aprovado


Primeira execução:

Processa


Segunda execução:

Ignora duplicidade
```

---

# 4. Tratar falhas

Sempre considerar:

- Mensagem inválida.
- Serviço indisponível.
- Erro temporário.

Estratégias:

- Retry.
- Dead Letter Queue.
- Logs.

---

# 5. Monitorar mensagens

Acompanhar:

- Quantidade de mensagens.
- Tempo de processamento.
- Falhas.
- Consumidores ativos.

---

# 6. Versionar eventos

Eventos podem mudar com o tempo.

Exemplo:

Versão antiga:

```json
{
"id":1
}
```

Nova versão:

```json
{
"id":1,
"usuarioId":10
}
```

Alterações devem ser planejadas.

---

# 7. Não exagerar no uso

Nem todo sistema precisa de mensageria.

Exemplo simples:

```text
Cadastro de usuário

↓

Salvar banco
```

Pode não precisar de uma fila.

---

# Erros comuns

- Usar mensageria apenas porque é uma tecnologia nova.
- Criar eventos sem significado.
- Não tratar mensagens duplicadas.
- Não monitorar filas.
- Enviar dados excessivos.
- Misturar regras de negócio com comunicação.

---

# Arquitetura recomendada

Uma organização comum:

```text
Controller

↓

Service

↓

Producer

↓

Broker

↓

Consumer

↓

Service

↓

Repository
```

---

# Cola rápida

### RabbitMQ

Ideal para:

```text
Fila de tarefas

↓

Processamento assíncrono
```

---

### Kafka

Ideal para:

```text
Eventos

↓

Grande volume

↓

Streaming
```

---

### Conceitos principais:

```text
Producer

Consumer

Message

Queue

Topic

Broker

Event
```

---

# Resumo

Mensageria é uma ferramenta importante para construir aplicações escaláveis e desacopladas.

Os principais usos são:

- Processamento assíncrono.
- Comunicação entre serviços.
- Eventos de negócio.
- Integrações.
- Processamento de grandes volumes.

No desenvolvimento backend com Spring Boot, conhecer RabbitMQ e Kafka é um diferencial importante para trabalhar com arquiteturas modernas e sistemas distribuídos.