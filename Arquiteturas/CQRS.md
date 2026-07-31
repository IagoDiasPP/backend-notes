# CQRS

**Objetivo:** Entender como funciona o padrão CQRS e como ele separa operações de leitura e escrita para melhorar organização e escalabilidade das aplicações.

---

# O que é CQRS?

CQRS (Command Query Responsibility Segregation) é um padrão arquitetural que separa:

```text
Operações de escrita

+

Operações de leitura
```

A ideia principal:

```text
Alterar dados e consultar dados possuem responsabilidades diferentes.
```

---

# Conceito principal

Em uma arquitetura tradicional:

```text
Controller

↓

Service

↓

Repository

↓

Banco
```

O mesmo modelo geralmente é utilizado para:

```text
Criar dados

Buscar dados

Atualizar dados
```

No CQRS, essas responsabilidades são separadas.

---

# Command

Commands representam operações que alteram o estado da aplicação.

Exemplos:

```text
Criar usuário

Atualizar pedido

Cancelar pagamento
```

Fluxo:

```text
Command

↓

Validação

↓

Regra de negócio

↓

Persistência
```

---

# Query

Queries representam operações de leitura.

Exemplos:

```text
Buscar usuário

Listar pedidos

Consultar relatório
```

Fluxo:

```text
Query

↓

Consulta

↓

Retorno dos dados
```

---

# Separação de responsabilidades

Com CQRS:

```text
             Aplicação


Command

↓

Escrita

↓

Banco de comandos



Query

↓

Leitura

↓

Banco de consultas
```

Cada lado pode ser otimizado de forma independente.

---

# Exemplo prático

Sistema de pedidos.

## Escrita

Usuário cria pedido:

```text
POST /pedidos

↓

CreateOrderCommand

↓

Salva pedido
```

---

## Leitura

Usuário consulta pedidos:

```text
GET /pedidos

↓

FindOrdersQuery

↓

Retorna dados
```

---

# Modelos separados

O CQRS permite utilizar modelos diferentes.

Exemplo:

Modelo de escrita:

```text
Pedido

id

cliente

status

itens
```

Modelo de leitura:

```text
PedidoResumo

id

nomeCliente

valorTotal
```

A consulta não precisa carregar toda a entidade.

---

# CQRS e Banco de Dados

É possível utilizar:

## Mesmo banco

Exemplo:

```text
Command

↓

Banco MySQL


Query

↓

Banco MySQL
```

---

## Bancos separados

Arquitetura mais avançada:

```text
Command

↓

Banco transacional


Query

↓

Banco otimizado para leitura
```

---

# CQRS e Event Sourcing

CQRS pode ser combinado com Event Sourcing.

Fluxo:

```text
Command

↓

Evento criado

↓

Estado atualizado

↓

Consulta sincronizada
```

Porém são conceitos diferentes.

CQRS:

```text
Separa leitura e escrita
```

Event Sourcing:

```text
Armazena eventos ocorridos
```

---

# CQRS em Spring Boot

Uma organização possível:

```text
src/main/java

├── command
│   ├── CreateUserCommand
│   └── UserCommandHandler
│
├── query
│   ├── FindUserQuery
│   └── UserQueryHandler
│
├── domain
│
└── infrastructure
```

---

# Vantagens

## Escalabilidade

Leitura e escrita podem crescer separadamente.

Exemplo:

```text
Muitos usuários consultando dados

↓

Escalar apenas leitura
```

---

## Performance

Consultas podem utilizar modelos otimizados.

---

## Organização

Cada operação possui uma responsabilidade clara.

---

# Desvantagens

CQRS adiciona complexidade.

Problemas:

- Mais classes.
- Mais componentes.
- Sincronização de dados.
- Maior dificuldade inicial.

---

# Quando utilizar?

Utilize CQRS quando:

- O sistema possui muitas leituras.
- Existem regras complexas de escrita.
- A aplicação precisa escalar partes específicas.
- Existem relatórios e consultas pesadas.

---

# Quando não utilizar?

Para aplicações simples:

```text
CRUD tradicional

↓

Normalmente é suficiente
```

---

# Erros comuns

- Utilizar CQRS em sistemas pequenos sem necessidade.
- Separar tudo sem motivo.
- Criar complexidade apenas por seguir padrão.
- Confundir CQRS com Event Sourcing.

---

# Boas práticas

- Separar claramente Commands e Queries.
- Manter regras de negócio no domínio.
- Utilizar quando existir necessidade real.
- Não criar separação exagerada.
- Avaliar custo e benefício.

---

# Cola rápida

### CQRS

Separação entre leitura e escrita.

---

### Command

Altera dados.

```text
Create

Update

Delete
```

---

### Query

Consulta dados.

```text
Find

Search

Report
```

---

### Fluxo

```text
Command

↓

Escrita


Query

↓

Leitura
```

---

# Resumo

CQRS organiza sistemas separando operações que modificam dados das operações que apenas consultam informações.

Fluxo:

```text
Comando

↓

Regra de negócio

↓

Persistência



Consulta

↓

Modelo de leitura

↓

Resposta
```

O objetivo é permitir sistemas mais organizados, escaláveis e preparados para cenários onde leitura e escrita possuem necessidades diferentes.