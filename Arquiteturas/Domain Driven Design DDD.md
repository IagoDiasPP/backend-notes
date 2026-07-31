:::writing{variant="document" id="58391"}
# Domain Driven Design (DDD)

**Objetivo:** Entender os principais conceitos do Domain Driven Design e como ele ajuda a criar sistemas alinhados com as regras de negócio.

---

# O que é DDD?

DDD (Domain Driven Design) é uma abordagem de desenvolvimento que coloca o domínio do negócio como o centro da aplicação.

A ideia principal:

```text
O código deve representar o negócio.
```

Em vez de organizar o sistema apenas pensando em banco ou tecnologia, o DDD busca modelar a aplicação de acordo com os problemas reais do negócio.

---

# O que é Domínio?

Domínio representa a área de conhecimento onde o sistema atua.

Exemplos:

```text
Sistema bancário

↓

Domínio financeiro
```

```text
Sistema hospitalar

↓

Domínio médico
```

O domínio contém:

- Regras de negócio.
- Processos.
- Conceitos importantes da aplicação.

---

# Objetivo do DDD

Os principais objetivos são:

- Criar sistemas mais próximos do negócio.
- Melhorar comunicação entre equipe técnica e especialistas.
- Organizar regras complexas.
- Reduzir problemas causados por interpretações erradas.

---

# Linguagem Ubíqua

Um dos principais conceitos do DDD.

É uma linguagem comum entre:

```text
Desenvolvedores

+

Especialistas do negócio
```

Exemplo:

Em um sistema de pagamentos:

```text
Pedido

Pagamento

Cancelamento

Reembolso
```

Esses termos devem possuir o mesmo significado para todos.

---

# Entidades

Entidades são objetos que possuem identidade própria.

Mesmo alterando seus dados, continuam sendo o mesmo objeto.

Exemplo:

```text
Usuário

id: 10

nome: João
```

Se o nome mudar:

```text
id: 10

nome: Carlos
```

Continua sendo o mesmo usuário.

---

# Value Objects

Value Objects representam valores sem identidade própria.

Eles são definidos pelo seu conteúdo.

Exemplo:

```text
Email

CPF

Endereço
```

Exemplo:

```text
email1@email.com
```

Não importa quem possui o email, o valor é o que importa.

---

# Aggregates

Aggregate é um conjunto de objetos tratados como uma unidade.

Ele possui uma entidade principal chamada:

```text
Aggregate Root
```

Exemplo:

```text
Pedido

├── ItemPedido
├── Produto
└── Valor
```

O acesso deve acontecer pelo:

```text
Pedido
```

e não diretamente pelo ItemPedido.

---

# Repositories

Repositories são responsáveis pela persistência das entidades.

Exemplo:

```java
interface PedidoRepository {

    Pedido salvar(Pedido pedido);

}
```

O domínio conhece o contrato:

```text
Repository

↓

Implementação externa
```

---

# Domain Services

Algumas regras não pertencem a uma única entidade.

Nesse caso utilizamos Domain Services.

Exemplo:

```text
Calcular desconto especial

Processar regra complexa
```

---

# Bounded Context

Representa uma divisão do domínio em áreas menores.

Exemplo:

Sistema grande:

```text
E-commerce

├── Pagamentos

├── Estoque

└── Entregas
```

Cada contexto possui suas próprias regras.

---

# DDD em Spring Boot

Uma organização possível:

```text
src/main/java

├── domain
│   ├── entity
│   ├── valueobject
│   └── service
│
├── application
│   └── usecase
│
├── infrastructure
│   └── repository
│
└── controller
```

---

# Exemplo de fluxo

```text
Controller

↓

Application Service

↓

Domínio

↓

Repository

↓

Banco
```

A regra de negócio permanece protegida.

---

# DDD x CRUD tradicional

CRUD tradicional:

```text
Tabela

↓

Entity

↓

Repository

↓

Controller
```

DDD:

```text
Negócio

↓

Domínio

↓

Casos de uso

↓

Infraestrutura
```

O foco muda de dados para comportamento.

---

# Quando utilizar?

Utilize DDD quando:

- O sistema possui regras complexas.
- Existe grande conhecimento de negócio.
- O projeto terá longa duração.
- Existem vários módulos.

---

# Quando não utilizar?

Para sistemas simples:

```text
CRUD simples

↓

DDD pode adicionar complexidade desnecessária
```

---

# Erros comuns

- Criar classes apenas com getters e setters.
- Colocar toda regra no Service.
- Usar DDD apenas como organização de pastas.
- Criar abstrações sem necessidade.

---

# Boas práticas

- Modelar o domínio antes do código.
- Utilizar linguagem do negócio.
- Manter regras próximas das entidades.
- Separar contextos quando necessário.
- Evitar domínio dependente de frameworks.

---

# Cola rápida

### DDD

Desenvolvimento orientado ao domínio.

---

### Domínio

Área de conhecimento do sistema.

---

### Entity

Objeto com identidade.

---

### Value Object

Objeto definido pelo valor.

---

### Aggregate

Grupo de objetos controlados por uma raiz.

---

### Bounded Context

Divisão do domínio em áreas independentes.

---

# Resumo

DDD busca criar sistemas onde o código representa melhor as regras reais do negócio.

Fluxo:

```text
Entendimento do negócio

↓

Modelagem do domínio

↓

Regras de negócio

↓

Implementação
```

O principal objetivo é criar aplicações mais organizadas, fáceis de evoluir e alinhadas com as necessidades do negócio.
:::