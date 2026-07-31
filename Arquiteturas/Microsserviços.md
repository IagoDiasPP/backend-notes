# Microsserviços

**Objetivo:** Entender o conceito de microsserviços, suas características e quando utilizar essa arquitetura.

---

# O que são Microsserviços?

Microsserviços são uma arquitetura onde uma aplicação é dividida em pequenos serviços independentes.

Cada serviço possui:

- Uma responsabilidade específica.
- Seu próprio código.
- Seu próprio ciclo de desenvolvimento.

Exemplo:

```text
Sistema de e-commerce

├── Serviço de usuários

├── Serviço de pedidos

├── Serviço de pagamentos

└── Serviço de estoque
```

---

# Monólito x Microsserviços

## Monólito

Toda aplicação fica em um único projeto.

```text
Aplicação

├── Usuários

├── Pedidos

├── Pagamentos

└── Estoque
```

Vantagens:

- Mais simples.
- Mais fácil de iniciar.

Desvantagens:

- Crescimento mais difícil.
- Deploy da aplicação inteira.

---

## Microsserviços

Cada parte é um serviço separado.

```text
Usuários API

Pedidos API

Pagamento API

Estoque API
```

Cada serviço pode ser atualizado e escalado separadamente.

---

# Comunicação entre serviços

Microsserviços precisam se comunicar.

Formas comuns:

## Síncrona

Utilizando HTTP:

```text
Serviço Pedido

↓

API Pagamento

↓

Resposta
```

Exemplo:

```text
REST

Feign Client
```

---

## Assíncrona

Utilizando eventos:

```text
Pedido criado

↓

Evento

↓

Pagamento processa
```

Exemplo:

```text
Kafka

RabbitMQ
```

---

# API Gateway

É uma porta de entrada para os serviços.

Fluxo:

```text
Cliente

↓

API Gateway

↓

Microsserviços
```

Responsabilidades:

- Roteamento.
- Autenticação.
- Controle de acesso.
- Rate Limit.

---

# Service Discovery

Em ambientes com muitos serviços, os endereços podem mudar.

O Service Discovery permite localizar serviços automaticamente.

Exemplo:

```text
Pedido Service

↓

Onde está o Pagamento Service?

↓

Registro de serviços retorna endereço
```

---

# Banco por serviço

Uma prática comum:

```text
Usuário Service

↓

Banco Usuários


Pedido Service

↓

Banco Pedidos
```

Cada serviço controla seus próprios dados.

---

# Vantagens

## Escalabilidade

É possível escalar apenas o serviço necessário.

Exemplo:

```text
Muitos pedidos

↓

Escalar apenas Pedido Service
```

---

## Independência

Times podem trabalhar em serviços diferentes.

---

## Resiliência

Uma falha pode ficar limitada a um serviço.

---

# Desvantagens

Microsserviços aumentam a complexidade.

Problemas:

- Mais infraestrutura.
- Comunicação entre serviços.
- Monitoramento mais difícil.
- Consistência de dados.

---

# Quando utilizar?

Utilize microsserviços quando:

- O sistema é grande.
- Existem muitos módulos independentes.
- É necessário escalar partes específicas.
- Existem equipes trabalhando separadamente.

---

# Quando não utilizar?

Para sistemas pequenos:

```text
CRUD simples

↓

Monólito geralmente é melhor
```

---

# Erros comuns

- Criar microsserviços sem necessidade.
- Dividir serviços de forma errada.
- Compartilhar banco entre todos.
- Ignorar observabilidade.

---

# Boas práticas

- Cada serviço deve ter uma responsabilidade clara.
- Evitar dependência excessiva entre serviços.
- Utilizar logs, métricas e tracing.
- Automatizar deploy.
- Definir comunicação adequada.

---

# Cola rápida

### Microsserviços

Aplicação dividida em serviços independentes.

---

### Comunicação

```text
REST

ou

Eventos
```

---

### Componentes comuns

```text
API Gateway

Service Discovery

Message Broker
```

---

# Resumo

Microsserviços dividem uma aplicação em serviços independentes que se comunicam entre si.

Fluxo:

```text
Cliente

↓

Gateway

↓

Serviços independentes

↓

Bancos e sistemas externos
```

Essa arquitetura facilita escalabilidade e evolução em sistemas grandes, mas aumenta a complexidade operacional.